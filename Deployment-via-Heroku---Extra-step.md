There was a recent update with Heroku and Postgres that will break our deployment steps. 

I have found two fixes (you choose which one you want!) until I can formally update the workshop and repo:

• Option 1: run this command from your project’s folder: heroku config:set PGSSLMODE=no-verify

• Option 2: add the following code to your server/db/db.js file (replacing the line where you define client)
let config;

if (process.env.DATABASE_URL) {
  config = {
    logging: false,
    operatorsAliases: false,
    dialect: "postgres",
    protocol: "postgres",
    ssl: true,
    dialectOptions: {
      ssl: {
        require: true,
        rejectUnauthorized: false,
      },
    },
  }
} else {
  config = {
    logging: false,
    operatorsAliases: false,
  }
}

const client = new Sequelize(dbUrl, config)