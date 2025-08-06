# RM! Messenger

## Inspired by Yahoo! Messenger

RM! Messenger is a modern chat application inspired by the classic Yahoo! Messenger, featuring file sharing, BUZZ notifications, customizable color themes, contact management, and rich emoticons.

---

## Features

-   Real-time chat with contacts
-   File sharing and BUZZ button
-   Account creation with validation
-   Customizable color themes
-   Add to Messenger requests and contact list management
-   Rich emoticon support

---

## Screenshots & Demos

![Main Messenger](Demo/RM!Messenger.gif)
![Search Feature](Demo/Search.gif)
![Chat Window](Demo/Chat.gif)
![Account Validation](Demo/Validations.gif)
![Pink & Indigo Theme](Demo/PinkAndIndigoTheme.png)
![Blue Theme](Demo/BlueChat.png)
![Black Theme](Demo/BlackChat.png)
![Add to Messenger Request](Demo/RM!AddToMessengerRequest.JPG)
![Add to Contacts List](Demo/RM!AddToContactList.gif)
![Emoticons](Demo/Emoticons.gif)

---

## Build & Setup Instructions (VS Code, .NET Framework, SQL Server)

### Prerequisites

1. **Windows OS**
2. **Visual Studio Build Tools 2022**
    - Download and install from: https://visualstudio.microsoft.com/visual-cpp-build-tools/
    - During installation, select ".NET desktop build tools".
3. **.NET Framework 4.7.2 Developer Pack**
    - Download and install from: https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472
4. **NuGet CLI**
    - Download `nuget.exe` from: https://www.nuget.org/downloads
    - Place `nuget.exe` in the project root.
    - If some packages do not restore automatically, manually extract the missing `.nupkg` files in `RM_Messenger/packages/` and copy their `build/`, `lib/`, or other required folders to the correct location.
5. **SQL Server Express 2022**
    - Download and install from: https://www.microsoft.com/en-us/sql-server/sql-server-downloads
6. **SQL Server Management Studio (SSMS)**
    - Download and install from: https://aka.ms/ssms

### Step 1: Restore NuGet Packages

Open a terminal in the project root and run:

```bash
./nuget.exe restore RM_Messenger/RM_Messenger.sln
```

If you see errors about missing build files or DLLs after restoring, see the Troubleshooting section below for instructions on manually extracting and installing missing packages and files.

### Step 2: Build the Project

From the project root, open a terminal and run the following commands to build:

```powershell
cd ./RM_Messenger/RM_Messenger
& "C:/Program Files (x86)/Microsoft Visual Studio/2022/BuildTools/MSBuild/Current/Bin/MSBuild.exe" RM_Messenger.csproj /p:Configuration=Release
```

You can also open a terminal directly in the `RM_Messenger/RM_Messenger` directory and run the MSBuild command above.

> If you get a "file is locked" error, make sure the app is not running. End any `RM_Messenger.exe` process in Task Manager.

### Step 3: Prepare Resources

Copy the `Resources` folder from the project to `bin/Release/Resources` so all required images (e.g., `OfflineProfilePicture.jpg`) are available at runtime.

### Step 4: Set Up the Database

1. Open SSMS and connect to your local SQL Server Express instance (`localhost\SQLEXPRESS`).
2. In SSMS, go to File > Open > File and select `RM_Messenger/RM_Messenger/Database/RMMessenger.sql` from your project directory.
3. Remove any hardcoded file paths if present (the script should work as-is for most setups).
4. Click "Execute" to run the script and create the database and all required tables and constraints.

### Step 5: Update Connection Strings

Edit `App.config` and set the connection string to:

```xml
<connectionStrings>
  <add name="RMMessengerEntities" connectionString="Data Source=localhost\SQLEXPRESS;Initial Catalog=RMMessenger;Integrated Security=True;TrustServerCertificate=True" providerName="System.Data.SqlClient" />
</connectionStrings>
```

### Step 6: Run the Application

Navigate to `bin/Release` and run:

```bash
./RM_Messenger.exe
```

### Troubleshooting

-   **Missing NuGet Packages or Build Files:**

    -   Run the restore command again.
    -   If files are still missing, manually download the required packages from [nuget.org](https://www.nuget.org/):
        -   [EntityFramework 6.4.0](https://www.nuget.org/packages/EntityFramework/6.4.0)
        -   [MaterialDesignThemes 3.0.1](https://www.nuget.org/packages/MaterialDesignThemes/3.0.1)
    -   Place the downloaded `.nupkg` files in the `RM_Messenger/packages/` directory.
    -   To extract the required files:
        1. Rename the `.nupkg` file to `.zip` (e.g., `EntityFramework.6.4.0.nupkg` → `EntityFramework.6.4.0.zip`).
        2. Open the zip archive using Windows Explorer or any zip tool.
        3. Locate the `build` folder inside the archive (e.g., `build/EntityFramework.props`, `build/MaterialDesignThemes.targets`).
        4. Copy the entire `build` folder (and any required DLLs from `lib/`) to the corresponding package directory in `RM_Messenger/packages/` (e.g., `RM_Messenger/packages/EntityFramework.6.4.0/build/`).
        5. After extraction, ensure the `build` folder and DLLs are present so MSBuild can find them during compilation.

-   **Database Connection Issues:** Ensure SQL Server is running and the connection string is correct.
-   **Resource Not Found Errors:** Make sure all images and files are present in `bin/Release/Resources`.
-   **File Locked During Build:** Close any running instances of the app or restart your computer.
