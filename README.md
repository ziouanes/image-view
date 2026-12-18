# Image View

A small Windows Forms application that stores images in a SQL Server database and displays them again. It was written to experiment with saving pictures as binary data (`image` / `varbinary` columns) and reading them back into a `PictureBox`.

## Features

- **Add**: choose an image file, convert it to PNG bytes and insert it into the `img` table
- **Show**: load the first stored image and display it with its id
- **Browse**: pick an image id from the drop-down list to display that image
- **Dénomination**: save an image together with a code (sigle) and a party name into a `Sigle` table

## Tech Stack

- C# / .NET Framework 4.7.2 (Windows Forms)
- ADO.NET (`System.Data.SqlClient`)
- Microsoft SQL Server / SQL Server Express

## Project Structure

```
image view.sln
image view/
├── Program.cs      # Entry point
├── Form1.cs        # Upload, display and browse logic
└── Form1.Designer.cs
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.7.2
- SQL Server (Express is enough) with:
  - a table `img` (`id` identity column, `img` image/varbinary column)
  - optionally a table `Sigle` (`Sigle`, `Dénomination` binary column, `Parti`) for the "Dénomination" button

### Build and run

1. Open `image view.sln` in Visual Studio.
2. Set the local connection string at the top of `image view/Form1.cs`, then copy `image view/connectionStrings.example.config` to `image view/connectionStrings.config` and put your own SQL Server server, database and credentials in it. `connectionStrings.config` is ignored by git, so the password stays on your machine.
3. Build and run the project.

## Usage

1. Click **Add** and choose an image: it is saved to the database and the id list is refreshed.
2. Select an id in the drop-down list (or click **show**) to display a stored image.
