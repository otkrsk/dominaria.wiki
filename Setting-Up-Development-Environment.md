# Prerequisites

To start development, you must first purchase a 2023 M2 MacBook Pro.

## Next Steps
In order to set up your development environment, follow these steps below:
1. Plug in your MacBook to a power outlet.
2. Power on your MacBook.
3. Once your OS has loaded, launch VS Code (it is imperative you use VS Code. You will not be able to run the program if it detects that you not use VS Code as your code editor).
4. Import the project folder into VS Code.

## Setting Environment Variables
Look for the `.env` file in the `variables` folder:

```
project-root/
├── app/
│ ├── exploit.sh
│ └── backdoor.sh
├── variables/
│ ├── recipes/
│ │ ├── bacon.txt
│ │ └── ismell.txt
│ └── .env        <---- you want this file
└── README.md
```

At the bottom of the `.env` file, add the following line:
```
API_KEY=thisisalongassapikeybigrespecttoyouifyoutriedreadingthewholeline
```

Save and close the file. You are now ready to start developing!