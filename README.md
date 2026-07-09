# 🚀 MEAN Stack Deployment on AWS EC2 

## 📌 Introduction

The MEAN stack is a popular, JavaScript-based technology framework used to build scalable, full-stack web and mobile applications.
The acronym represents the four technologies that make up the MEAN stack

- **MongoDB** – A NoSQL database for storing application data.
- **Express.js** – A backend framework for building RESTful APIs.
- **AngularJS** – AngularJS – A JavaScript-based front-end framework developed by Google for building dynamic single-page applications.
- **Node.js** – A JavaScript runtime that executes server-side code.

![MEAN Stack](images/image%20mean.jpg)

# 🚀 Step 1: Launch an AWS EC2 Instance

I launched a new EC2 instance on Amazon Web Services with the following configuration:

- **Instance Name:** Kay Mean Server
- **Instance Type:** t3.micro
- **Operating System:** Ubuntu Server 24.04 LTS
- **AWS Region:** us-east-1

### 🔐 Configure Security Group

I created a new key pair and attached an existing security group with the following inbound rules:

- SSH (Port **22**) – Remote server access
- HTTP (Port **80**) – Web traffic
- HTTPS (Port **443**) – Secure web traffic

![MEAN Stack](images/EC2%20launch.png)

# 🚀 Step 2: Install Node.js

Using the following command, connect to Ubuntu virtual server

```text
ssh -i <key-pair> ubuntu@<Public-IP>
```

After connecting to the EC2 instance using SSH, I updated the Ubuntu packages.

```bash
sudo apt update
sudo apt upgrade -y
```

![Update Ubuntu](images/ubuntu%20update.png)

![Update Ubuntu](images/ubuntu%20update2.png)

![Upgrade Ubuntu](images/ubuntu%20upgrade.png)

### Install Node.js

To install the latest LTS version of Node.js, I first added certiificates and the NodeSource repository.

```bash
sudo apt -y install curl dirmngr apt-transport-https lsb-release ca-certificates
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
```

![Add Certificate](images/add%20cert.png)

![Add Certificate](images/add%20repo.png)

Then I installed Node.js.

```bash
sudo apt install -y nodejs
```

![Install Node.js](images/install%20node.png)

![Install Node.js](images/install%20node2.png)

Verify the installation.

```bash
node -v
npm -v
```

![Verify Node.js](images/verify%20node.png)

---

# 🚀 Step 2: Install MongoDB

MongoDB stores data in flexible JSON-like documents called BSON documents. In our project application we are adding book records to MongoDB that contains Bokk Name, ISBN Number, Author, and Number Pages.

***Import MongoDB Repository Key***

Update packages

```bash
sudo apt update
sudo apt install -y gnupg curl
```

![Verify Node.js](images/update%20packages.png)

Then import the MongoDB public key

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | \
sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg
```

![Verify Node.js](images/add%20key.png)

Add the MongoDB repository for Ubuntu 24.04

```bash
echo "deb [ arch=amd64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
```
---

Update packages

```bash
sudo apt update
```
![Verify Node.js](images/addupdate%20mongo.png)

**Install MongoDB**

```bash
sudo apt install -y mongodb-org
```

![Verify Node.js](images/install%20mongo.png)

![Verify Node.js](images/install%20mongo2.png)

---

Check MongoDB version

```bash
mongod --version
```

![Verify Node.js](images/mongo%20version.png)

Then check the status of the MongoDB, whether it is running properly.

```bash
sudo systemctl status mongod
```

![Verify Node.js](images/mongo%20version.png)

Then start MongoDB and enable it to start automatically whenever the server boots. Then recheck the status.

```bash
sudo systemctl start mongod
sudo systemctl enable mongod
sudo systemctl status mongod
```

![Verify Node.js](images/mongo%20running.png)

**Install Body Parser package**

```bash
sudo npm install body-parser
```

![Verify Node.js](images/install%20bodyparser.png)


---

**Create A New Directory**

We need to create a new folder called ***Books.***
Navigate to the directory and initialise npm project on the it.

```bash
mkdir Books && cd Books
npm init -y
```

![Verify Node.js](images/install%20bodyparser.png)

In the Books directory, create ***server.js*** file.

```bash
nano server.js
```
Add this code

```bash
const express = require('express');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const path = require('path');

const app = express();
const PORT = process.env.PORT || 3300;

// MongoDB connection
mongoose.connect('mongodb://localhost:27017/test', {})
.then(() => console.log('MongoDB connected'))
.catch(err => console.error('MongoDB connection error:', err));

app.use(express.static(path.join(__dirname, 'public')));
app.use(bodyParser.json());

require('./apps/routes')(app);

app.listen(PORT, () => {
    console.log(`Server up: http://localhost:${PORT}`);
});
```

![Verify Node.js](images/serverjs%20code.png)

---

# 🚀 Step 3: Install Express.js and Set Up Routes to the Server

We will be using Express.js to pass book information to and fro our MongoDB database.

We will equally Mongoose package to establish schema for the database to store data for our book register.

Install Express.js

```bash
sudo npm install express
```
And then Mongoose

```bash
sudo npm install mongoose
```
![Verify Node.js](images/express%20mongoose.png)

---
**Create A New File**

Inside the **Books** directory, create a new folder called, ***apps*** and change directory to the folder.

```bash
mkdir apps && cd apps
```
Then create a ***routes.js*** file in the ***apps*** folder.

```bash
nano routes.js
```
Then add the following code:

```bash
const Book = require('./models/book');
const path = require('path');

module.exports = function(app) {

    app.get('/book', async (req, res) => {
        try {
            const books = await Book.find();
            res.json(books);
        } catch (err) {
            res.status(500).json({
                message: 'Error fetching books',
                error: err.message
            });
        }
    });

    app.post('/book', async (req, res) => {
        try {
            const book = new Book({
                name: req.body.name,
                isbn: req.body.isbn,
                author: req.body.author,
                pages: req.body.pages
            });

            const savedBook = await book.save();

            res.status(201).json({
                message: 'Successfully added book',
                book: savedBook
            });
        } catch (err) {
            res.status(400).json({
                message: 'Error adding book',
                error: err.message
            });
        }
    });

    app.delete('/book/:isbn', async (req, res) => {
        try {
            const result = await Book.findOneAndDelete({
                isbn: req.params.isbn
            });

            if (!result) {
                return res.status(404).json({
                    message: 'Book not found'
                });
            }

            res.json({
                message: 'Successfully deleted the book',
                book: result
            });

        } catch (err) {
            res.status(500).json({
                message: 'Error deleting book',
                error: err.message
            });
        }
    });
    app.use((req, res) => {
    res.sendFile(path.join(__dirname, '../public', 'index.html'));
});

};
```

![Verify Node.js](images/routes%20code.png)

![Verify Node.js](images/routes%20code2.png)

Create new folder named ***models*** in the **apps** and locate the directory.

```bash
mkdir models && cd models
```

Create ***book.js*** in the **models** directory.

```bash
nano book.js
```
Add the following code

```bash
const mongoose = require('mongoose');

const bookSchema = new mongoose.Schema({
    name: { type: String, required: true },
    isbn: { type: String, required: true, unique: true, index: true },
    author: { type: String, required: true },
    pages: { type: Number, required: true, min: 1 }
}, {
    timestamps: true
});

module.exports = mongoose.model('Book', bookSchema);
```

![Verify Node.js](images/code%20bookjs.png)

---

**Access Routes with Angular.js**

Angularjs provides a web framework for creating dynamic views in web applications.

In our project root directory, create a folder named ***public.*** Create a file, ***script.js*** in the ***public*** folder 

```bash
mkdir public && cd public
nano script.js
```

![Verify Node.js](images/cmd%20scriptjs.png)

Add the following code

```bash
angular.module('myApp', [])
    .controller('myCtrl', function($scope, $http) {

        function fetchBooks() {
            $http.get('/book')
                .then(response => {
                    $scope.books = response.data;
                })
                .catch(error => {
                    console.error('Error fetching books:', error);
                });
        }

        fetchBooks();

        $scope.del_book = function(book) {
            $http.delete(`/book/${book.isbn}`)
                .then(() => {
                    fetchBooks();
                })
                .catch(error => {
                    console.error('Error deleting book:', error);
                });
        };

        $scope.add_book = function() {
            const newBook = {
                name: $scope.Name,
                isbn: $scope.Isbn,
                author: $scope.Author,
                pages: $scope.Pages
            };

            $http.post('/book', newBook)
                .then(() => {
                    fetchBooks();

                    // Clear form fields
                    $scope.Name = $scope.Isbn = $scope.Author = $scope.Pages = '';
                })
                .catch(error => {
                    console.error('Error adding book:', error);
                });
        };
    });
```

![Verify Node.js](images/code%20scriptjs.png)

![Verify Node.js](images/code%20scriptjs2.png)

---

Create ***index.html*** file in the **public** folder

```bash
nano index.html
```
Then add this code

```bash
<!DOCTYPE html>
<html ng-app="myApp" ng-controller="myCtrl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Management</title>

    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
    <script src="script.js"></script>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
        }

        table {
            border-collapse: collapse;
            width: 100%;
        }

        th,
        td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }

        th {
            background-color: #f2f2f2;
        }

        input[type="text"],
        input[type="number"] {
            width: 100%;
            padding: 5px;
        }

        button {
            margin-top: 10px;
            padding: 5px 10px;
        }
    </style>
</head>

<body>

    <h1>Book Management</h1>

    <h2>Add New Book</h2>

    <form ng-submit="add_book()">
        <table>
            <tr>
                <td>Name:</td>
                <td><input type="text" ng-model="Name" required></td>
            </tr>

            <tr>
                <td>ISBN:</td>
                <td><input type="text" ng-model="Isbn" required></td>
            </tr>

            <tr>
                <td>Author:</td>
                <td><input type="text" ng-model="Author" required></td>
            </tr>

            <tr>
                <td>Pages:</td>
                <td><input type="number" ng-model="Pages" required></td>
            </tr>
        </table>

        <button type="submit">Add Book</button>
    </form>

    <h2>Book List</h2>

    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>ISBN</th>
                <th>Author</th>
                <th>Pages</th>
                <th>Action</th>
            </tr>
        </thead>

        <tbody>
            <tr ng-repeat="book in books">
                <td>{{book.name}}</td>
                <td>{{book.isbn}}</td>
                <td>{{book.author}}</td>
                <td>{{book.pages}}</td>
                <td>
                    <button ng-click="del_book(book)">Delete</button>
                </td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```

![Verify Node.js](images/code%20html.png)

![Verify Node.js](images/code%20html2.png)

![Verify Node.js](images/code%20html3.png)

**Start Server**
On the Books directory, start the server.

```bash
node server.js
```

![Verify Node.js](images/start%20server.png)

---

## Configure Port 3300

Open your EC2 Security Group.

Add an inbound rule:

| Type | Port | Source |
|------|------|--------|
| Custom TCP | 3300 | Anywhere (0.0.0.0/0) |

Then test the application in your browser.

```text
http://<Public-IP>:3300
```
The following screenshot shows that it is working fine

![Verify Node.js](images/browser%20result.png)

**Test Application**

Test the Book App by adding and deleting books information. It worked perfectly!

![Verify Node.js](images/test%20app.png)

# 🎯 What I Learned

This project gave me practical experience deploying a complete MEAN
stack application on an AWS EC2 Ubuntu server. I learned how to
provision and configure a cloud-based Linux server, install and manage
Node.js and MongoDB, and build RESTful APIs using Express.js and
Mongoose. I also connected an AngularJS frontend to MongoDB through
Express, enabling users to add, retrieve and delete book records.
Troubleshooting dependency conflicts, MongoDB configuration, Express
routing, file permissions and JavaScript errors improved my debugging
and deployment skills.

# 📚 Read More!

-   AWS EC2: https://docs.aws.amazon.com/ec2/
-   Node.js: https://nodejs.org/docs/latest/api/
-   Express.js: https://expressjs.com/
-   MongoDB: https://www.mongodb.com/docs/
-   Mongoose: https://mongoosejs.com/docs/
-   AngularJS: https://docs.angularjs.org/
