Sezzle Calculator

Prerequisites 
Before running the project, you need to install the core engines.

Backend Setup (Go)

- Install Go (1.21)
Download the installer for your operating system from golang.org/dl.

Run the installer and follow the prompts. To verify, run "go version"

- Navigate to backend directory (sezzle-backend)

- Run the Server using Docker (explained below) or by running the command "go run main.go". You should see a message like Server started on :8080.

Note: Handles POST requests at /calculate 
http://localhost:8080/calculate



Frontend Setup (React + Vite)

- Install Node.js 1.21 & npm 11.9.0

- Open a new terminal window.
 
- Navigate to the frontend director (sezzle-frontend)

- Install all necessary packages defined in package.json (npm install)



How to run the projects using Dockerfile

- Open your terminal in the root directory of the projects and run "docker-compose up --build"

- Once the terminal shows that the services are up and running, you can access the app through your browser:
    Frontend: http://localhost:5173
    Backend: http://localhost:8080/calculate



Unit Testing and Examples of HTTP calls

- In Visual Studio Code, install the extension REST Client from Huachao Mao.

- Open test.http located in the backend folder.

- You will see a clickable text above each request that says "Send Request".Click it to send the JSON payload to the server.

- There are various use scenarios and possible errors tested in the test.http file, fell free to add anything you would like.



Design decisions

While I have limited experience in React and was completely new to Go, I embraced this opportunity to expand my technical stack. I am very grateful for the opportunity to learn something new.

My goal is always to understand rather than "just code". I used AI to better understand the mechanics of both techonologies required (Go and React)

I chose to use Standard Library Go instead of frameworks (like Gin or Echo). I wanted to learn the core fundamentals of Go since is very new to me, also i thought it was best for me to understand Go as a whole, not just learning how to use a framework.

Drawing from my experience using Swagger in my Java Backend Projects, I wanted a way to document and test the API. I implemented a test.http file using the VS Code REST Client extension.

For the frontend, I did decide to use Vite and Tailwind CSS. Developing a custom CSS architecture from scratch would have consumed time better spent on backend reliability, integration and code design. By leveraging these tools, I was able to deliver a polished, responsive interface in time.

Despite the size of the project, I decided to follow a separation of concerns. I find this a better way to make the code scalable and maintaniable.

A major priority for this frontend was also adhering to SOLID principles to ensure the code is robust and easy to extend. For example, I applied the Single Responsibility Principle in my Go backend, by separating functions like enableCORS (CORS config), Validate (business logic) and performCalculation (for mathematical calculations).

Some of the prompts used were:

- Why is my browser sending an OPTIONS request before the POST?

- The frontend payload shows a negative number (e.g., -1), but the backend isn't processing it as expected. How does Go’s json.NewDecoder handle signed floats, and what struct types should I use to ensure negative signs are preserved?

- I want to avoid putting API fetch calls directly inside my React components. How can I create a separate Service Layer in TypeScript to handle HTTP communication, adhering to the Single Responsibility Principle?

- Please give me some options to test my API, like Swagger for Java SpringBoot projects

- How can I use a .http file within VS Code to create a reproducible test suite for my API endpoints










