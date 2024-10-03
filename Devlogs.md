# Devlog 1: Initial Setup
Date: 24.09.2024

Set up the Stock Valuation project using Spring Boot. Added key dependencies like Spring Web, Spring Data JPA, H2 Database (for testing), and Alpha Vantage API for real-time stock price retrieval. Managed dependencies using Maven, preparing the project for future expansion. Created core structure including domain models for `PortfolioUser.java`, `Portfolio.java`, `StockTransaction.java`, and `Stock.java`.

# Devlog 2: Test Branch and Controller for Portfolio and Stock Transactions
Date: 25.09.2024

Created a test-branch to implement `TestController.java`. Enabled portfolio creation and stock buying via Postman using the `/create-user` and `/buy-stock` endpoints. Integrated `StockService.java` for fetching real-time prices from Alpha Vantage. Used H2 database for local testing of portfolio and stock transaction functionalities, ensuring correct interaction with database tables.

# Devlog 3: Controller Implementation and H2 Testing
Date: 25.09.2024

Added more core functionalities by creating `PortfolioController.java` and `UserController.java` for user and portfolio management. Additionally, I performed H2 testing to verify that all endpoints functioned as expected.

# Devlog 4: MySQL Integration and Environment Variables Setup
Date: 25.09.2024

Integrated MySQL as the main database for the project and replaced sensitive credentials with environment variables using the dotenv library for secure configuration. A new API key was generated and the old one was terminated.

# Devlog 5: Portfolio View and Stock Transactions using thymeleaf
Date: 25.09.2024

* Implemented website functionality for users to view their portfolio.
* Added the ability for users to buy and sell stocks within their portfolio.
* The portfolio page dynamically displays stock transactions and updates based on user actions.

# Devlog 6: Project Improvements and Error Handling
Date: 26.09.2024

Added the default 404 page to handle "Page Not Found" errors, ensuring users don't encounter random error pages. Cleaned up unnecessary dependencies from the project and implemented basic CSS improvements for a cleaner layout. Performed various code cleanups to improve readability and maintainability.

# Devlog 7: RestClient & SQL
Date: 28.09.2024 -> 30.09.2024

Refactored the project to replace CloseableHttpClient with the more modern and efficient RestClient for handling API requests. Additionally, performed code-cleanup to remove unused imports and redundant code. Introduced SQL schema files for structured database initialization, ensuring consistent table creation across environments.

# Devlog 8: Design & SQL
Date: 03.10.2024

Refactored the domain entities, repositories, and controllers to simplify the overall design and improve maintainability. This update streamlined the handling of stock transactions, making it easier to manage user portfolios. Additionally, a new portfolio website design was implemented along with necessary SQL modifications to support the updated structure.