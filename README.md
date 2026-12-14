# Perfume production and sales system (C# / .NET 8)

A console application that simulates a small perfumery, from growing the plants to issuing a fiscal receipt. When a customer buys a perfume, the order goes back through the whole supply chain: storage asks for packages, packaging asks for finished perfumes, and if there aren't enough, processing harvests plants and makes new ones.

Built as a team project for the course *Elementi razvoja softvera* (Elements of Software Development) at the Faculty of Technical Sciences, University of Novi Sad.

## What it does

- **Users and roles.** Registration and login with two roles: *seller* (`Prodavac`) and *sales manager* (`MenadzerProdaje`). Only the sales manager can see the list of all issued receipts.
- **Catalogue and sales.** The user picks a perfume from the catalogue, the quantity, retail or wholesale, and the payment method (cash, bank transfer or card). The app then issues and saves a fiscal receipt. A 150 ml bottle costs 2,000 RSD and a larger one 3,000 RSD.
- **Plant overview.** Every user can see the current plants: common and Latin name, oil strength, country of origin and state (planted, harvested, processed).

## How a sale moves through the system

```
Sale ──▶ Storage ──▶ Packaging ──▶ Processing ──▶ Production
         (sends       (packs        (turns          (plants and
         packages)    perfumes)     plants into     harvests
                                    perfumes)       plants)
```

1. **Sales** validates the order and asks the storage service for packages with the right perfume.
2. **Storage** depends on who is logged in:
   - the *distribution centre* (sales manager) sends up to 3 packages at once, 0.5 s per package,
   - the *warehouse* (seller) sends 1 package at a time, with a 2.5 s delay.
3. **Packaging** sends an already packed package if one exists. If not, it packs finished perfumes into a new one.
4. **Processing** steps in when there aren't enough finished perfumes. It works out how many plants are needed for the requested number and size of bottles, takes harvested plants (production plants and harvests more if needed), balances the oil strength of each plant and creates the perfumes.
5. Sales removes the sold perfumes from stock, calculates the total and stores the receipt.

Every step writes to a log file (`[INFO]`, `[WARNING]` or `[ERROR]`, with date and time).

## Architecture

The solution is split into layers, and each layer only depends on the interfaces defined in `Domain`:

| Project        | Contents |
|----------------|----------|
| `Domain`       | Models, enums, constants, service and repository interfaces, helpers |
| `Database`     | JSON "database" (`db.json`) and repository implementations |
| `Services`     | Business logic: authentication, production, processing, packaging, storage, sales, logging |
| `Presentation` | Console menus |
| `Application`  | Entry point. Creates the repositories and services and wires them together |
| `Tests`        | NUnit tests with Moq for the models and services |

The storage strategy (distribution centre or warehouse) is chosen at login, based on the user's role, and passed into the sales service through its interface.

## Running it

Requirements: .NET 8 SDK. Visual Studio 2022 is the easiest way.

1. Open `Projekat/ERS_PROJEKAT.sln`.
2. Set `Application` as the startup project and run it.

The app finds `db.json` and `log.txt` relative to its build output folder (`Application/bin/Debug/net8.0`). If you run it from the command line, build first and start it from that folder:

```
cd Projekat
dotnet build
cd Application/bin/Debug/net8.0
dotnet Application.dll
```

`db.json` already contains sample users, plants, perfumes and receipts. You can register a new user from the start menu.

## Tests

```
cd Projekat
dotnet test
```

28 NUnit tests cover the domain models and the authentication, sales and storage services. Repositories are mocked with Moq.

## My part

I implemented registration, login and authentication, the processing service, unpacking packages for a sale, and the sales logic that produces the fiscal receipt, and I wired the services together in `Application`.
