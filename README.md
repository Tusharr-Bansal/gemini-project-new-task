# Task Runner Application

This is a simple, single-page web application that allows users to define and 'run' tasks with a specified name. It tracks the last task run and maintains a history of all previous runs using local storage.

## Features

-   **Define Task Name:** Input field to enter the name of the task.
-   **Start Test Run:** Button to initiate a 'test run' for the defined task.
-   **Current Status:** Displays the name of the most recently executed task.
-   **Run History:** Keeps a list of all tasks that have been run, ordered from newest to oldest.
-   **Persistence:** Task history is saved in the browser's local storage, so it persists across sessions.
-   **Responsive Design:** Built with Tailwind CSS, ensuring a consistent and user-friendly experience across various devices.

## Technologies Used

-   **HTML5:** For the core structure of the web page.
-   **Tailwind CSS:** A utility-first CSS framework for styling and responsiveness.
-   **JavaScript (Vanilla):** For all application logic and DOM manipulation.
-   **Local Storage:** To persist the run history in the browser.

## How to Use

1.  **Clone or Download:** Get the `index.html` file.
2.  **Open in Browser:** Simply open the `index.html` file in any modern web browser (e.g., Chrome, Firefox, Safari, Edge).
3.  **Enter Task Name:** Type the desired name for your test run into the input field.
4.  **Start Run:** Click the "Start New Test Run" button (or press Enter) to log the task.
5.  **View History:** The "Current Status" section will update with your latest task, and the "Run History" will display all your recorded tasks.

## Development

This application is a single HTML file with inline CSS (via Tailwind CDN) and JavaScript. No build steps or external dependencies are required beyond a web browser with internet access (for the Tailwind CDN).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.