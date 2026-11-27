Online Book Store — Requirement Analysis & QA DocumentationThis repository contains the requirement analysis and test documentation for an Online Book Store e-commerce platform as part of the Manual QA Testing assignment.📌 Project OverviewThe objective is to document user expectations, system workflows, functional and non-functional requirements, and testable acceptance criteria using Gherkin syntax.📄 File IncludedRequirement_Analysis_Online_Book_Store.docx — Complete requirement documentation file for submission.🛠️ Summary of Requirements1. Functional Requirements (FRs)FR-01 (User Account): User registration and authentication.FR-02 (Book Catalog): Categorized browsing with filters, sorting, and pagination.FR-03 (Search Engine): Keyword search by Title, Author, or Category.FR-04 (Book Details): Product view with cover art, stock, rating, and price.FR-05 (Shopping Cart): Add, update quantity, remove items, and view total.FR-06 (Checkout & Payment): Shipping collection and secure payment processing.FR-07 (Order Confirmation): Order ID generation and email receipt dispatch.2. Non-Functional Requirements (NFRs)NFR-01 (Performance): Page load response time $< 2.0$ seconds.NFR-02 (Security): Encrypted transactions via HTTPS/TLS 1.3 and PCI-DSS compliance.NFR-03 (Availability): $99.9\%$ system uptime.NFR-04 (Usability): WCAG 2.1 Level AA accessibility and responsive design.NFR-05 (Scalability): Support for up to 5,000 concurrent active users.📝 User Stories & Gherkin Acceptance CriteriaUS-01: Search BooksAs a shopper, I want to search for books by keyword so that I can find specific titles quickly.Scenario: Successful book search
  Given the user is on the homepage
  When the user searches for "Harry Potter"
  Then the system displays all matching book results.

Scenario: Search with no matches
  Given the user is on the search page
  When the user searches for an invalid keyword "xyz12399"
  Then the system displays a "No books found" message.
US-02: Add to CartAs a buyer, I want to add items to my shopping cart so that I can purchase them together.Scenario: Add in-stock book to cart
  Given the user is on the book detail page for "The Great Gatsby"
  When the user clicks "Add to Cart"
  Then the item is added and the cart badge count updates.

Scenario: Out-of-stock item
  Given the user is on a book detail page with 0 stock
  When the user views the page
  Then the "Add to Cart" button is disabled.
US-03: User RegistrationAs a visitor, I want to register an account so that I can save shipping details and order history.Scenario: Successful registration
  Given the user is on the registration page
  When valid account details are submitted
  Then the account is created and the user is logged in.

Scenario: Duplicate email registration
  Given the user is on the registration page
  When an existing registered email is submitted
  Then the system displays "An account with this email already exists".
US-04: Modify Shopping CartAs a shopper, I want to edit or remove items in my cart so that I can manage my order total.Scenario: Update item quantity
  Given the user has 1 copy of "Clean Code" in the cart
  When the quantity is changed to 3
  Then the item subtotal and total balance update.

Scenario: Remove item from cart
  Given the cart contains items
  When the user clicks "Remove" on an item
  Then the item is deleted and the cart total recalculates.
US-05: Checkout & PaymentAs a buyer, I want to pay via credit card so that my order can be processed and delivered.Scenario: Successful checkout
  Given the user is on the checkout page with valid cart items
  When valid payment details are submitted and "Place Order" is clicked
  Then payment is processed, an Order ID is generated, and a confirmation email is sent.

Scenario: Payment declined
  Given the user is on the payment page
  When invalid or declined card details are submitted
  Then an error message is displayed and the cart items are retained.
🎯 Tasks Completed[x] 
Documented user expectations and workflows[x] 
Defined 7 Functional Requirements[x] 
Defined 5 Non-Functional Requirements[x] 
Created 5 User Stories[x] 
Written 10 Gherkin Acceptance Scenarios (Given-When-Then)
