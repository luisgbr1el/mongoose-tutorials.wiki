# DB Connection
Firstly, you need to import `mongoose` package.
```js
const mongoose = require("mongoose");
```

***

Then you can connect with your database.
```js
mongoose.connect(
  "SERVER_URL",
  {
    useNewUrlParser: true,
    useUnifiedTopology: true,
    useFindAndModify: false,
  }
);
```
> "SERVER_URL" string is generated when you create a database.

You can view what each these boolean values means in [Mongoose Docs](https://mongoosejs.com/docs/api/document.html).

***
## Example files
- [connectWithDatabase.js](https://github.com/luisgbr1el/mongoose-tutorials/blob/main/connection/connectWithDatabase.js)