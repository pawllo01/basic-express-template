# Basic Express Template

```js
require('dotenv').config();
const express = require('express');
const cors = require('cors');

const usersRouter = require('./routes/users');

const app = express();
app.use(express.json());
app.use(cors());

// root route
app.get('/', (req, res) => {
  res.json({ message: 'Hello API' });
});

// routes
app.use('/api/users', usersRouter);

// 404 page
app.use((req, res) => {
  res.status(404).json({ error: 'Not found', path: req.originalUrl });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```
