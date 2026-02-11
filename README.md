# oddball-code-challenge-repo-1770840841538-doe-senior-full-stack-engineer

# Coding Challenge

## Problem Description
Hello John, as part of your application for the Senior Full Stack Engineer position, we have prepared a coding challenge that reflects the expectations for this senior level role. You will be responsible for building a simple application using Agentic AI, which will allow users to input data that will be processed and displayed back to them.

## Requirements
- Create a front-end interface where users can input their details (name, age, and a brief description).
- Implement a back-end API that processes the input data and returns a summary.
- Ensure the front-end and back-end communicate effectively.
- The application should handle errors gracefully and provide meaningful feedback to the users.
- Use any front-end framework/library and back-end technology you prefer.

## Technical Specifications  
- The front-end should be responsive and user-friendly.
- The back-end should be able to handle JSON requests and responses.
- You may use any database for storage (optional).
- Ensure the code is clean, well-structured, and follows best practices.

## Starter Files

### File 1: index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>User Input Form</title>
</head>
<body>
    <h1>User Input Form</h1>
    <form id="userForm">
        <label for="name">Name:</label>
        <input type="text" id="name" required>
        <label for="age">Age:</label>
        <input type="number" id="age" required>
        <label for="description">Description:</label>
        <textarea id="description" required></textarea>
        <button type="submit">Submit</button>
    </form>
    <div id="response"></div>

    <script>
        document.getElementById('userForm').addEventListener('submit', function(event) {
            event.preventDefault();
            let name = document.getElementById('name').value;
            let age = document.getElementById('age').value;
            let description = document.getElementById('description').value;

            fetch('/api/user', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify({ name, age, description })
            })
            .then(response => response.json())
            .then(data => {
                document.getElementById('response').innerText = data.summary;
            })
            .catch(error => {
                document.getElementById('response').innerText = 'Error occurred: ' + error.message;
            });
        });
    </script>
</body>
</html>
```

### File 2: server.js  
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const app = express();
const PORT = process.env.PORT || 3000;

app.use(bodyParser.json());

app.post('/api/user', (req, res) => {
    const { name, age, description } = req.body;

    if (!name || !age || !description) {
        return res.status(400).json({ error: 'All fields are required!' });
    }

    const summary = `User ${name} is ${age} years old. Description: ${description}`;
    res.json({ summary });
});

app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

### File 3: package.json (if applicable)
```json
{
  "name": "user-input-app",
  "version": "1.0.0",
  "description": "A simple user input application",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.17.1",
    "body-parser": "^1.19.0"
  }
}
```

## Sample Data (if applicable)
```csv
name,age,description
John Doe,30,Software Engineer
Jane Smith,25,Graphic Designer
```

## Evaluation Criteria
- Code quality and organization
- Functionality of both front-end and back-end
- User experience on the front-end
- Error handling and validation
- Use of best practices in coding

## Submission Instructions
Please submit your completed challenge in a zip file containing all the source files. Make sure to include a README file with instructions on how to run your application.