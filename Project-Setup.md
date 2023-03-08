## Clone Repo

- Use git client on your local mashine and run this command:

```
git clone https://github.com/Strayker-Software/Binder.git
```

- Or use other options provided by GitHub, presented below:

![image](https://user-images.githubusercontent.com/45916090/223840779-9754bf28-dcc1-4d99-bbe3-df717e7ae4d3.png)

## Setup Web Frontend

- Enter `binder-web-frontend` folder,
- Run the following commands:

```
npm install
npm run dev
```

This will run development environment build and web server to provide website to you.

## Setup Web Backend

- Enter `binder-web-backend` folder,
- Open `Binder.sln` file with Visual Studio (2022 edition is recommended for best performance),
- Click on debug build (IIS) and wait until finish, web browser should show up with Swagger page open,

## Setup Database

- Install some MySQL database provider app (can be database engine instance or web service pack like XAMPP, etc.), MySQL server must be in version 10.4.27,
- Start DBMS, wait until initialization finish,

## Check Setup

- Move to web browser, open http://localhost:4200 and wait until page load,
- If page has loaded setup of frontend was finished with success,
- Try to perform some action, like saving task to table,
- If this action was also done without any errors, setup of backend and database was finished with success,