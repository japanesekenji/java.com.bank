# Bank Customer API

A lightweight, efficient RESTful service built with Spring Boot designed to manage bank customer records. This application provides a full suite of CRUD (Create, Read, Update, Delete) operations to handle customer profiles.

## Technologies Used
*   **Java**
*   **Spring Boot**
*   **REST API**

## API Endpoints

All requests should be directed to `http://localhost:8080/api/customers`.

### 1. Create Customer
*   **Method:** `POST`
*   **Endpoint:** `/api/customers`
*   **Description:** Register a new customer.
*   **Payload Example:**
    ```json
    {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "phoneNumber": "1234567890"
    }
    ```

### 2. Get All Customers
*   **Method:** `GET`
*   **Endpoint:** `/api/customers`
*   **Description:** Retrieve a list of all registered customers.

### 3. Get Customer by ID
*   **Method:** `GET`
*   **Endpoint:** `/api/customers/{id}`
*   **Description:** Retrieve details for a specific customer.

### 4. Update Customer
*   **Method:** `PUT`
*   **Endpoint:** `/api/customers/{id}`
*   **Description:** Modify existing customer information.
*   **Payload Example:**
    ```json
    {
      "firstName": "Jane",
      "lastName": "Smith",
      "email": "jane.smith@example.com",
      "phoneNumber": "9876543210"
    }
    ```

### 5. Delete Customer
*   **Method:** `DELETE`
*   **Endpoint:** `/api/customers/{id}`
*   **Description:** Remove a customer record from the system.

## Setup Instructions

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/japanesekenji/java.com.bank.git
    
```
2.  **Build the Project:**
    Ensure you have Java and Maven installed. Run:
    ```bash
    mvn clean install
    ```
3.  **Run the Application:**
    ```bash
    mvn spring-boot:run
    ```
4.  **Testing:**
    The application will start on `localhost:8080`. You can use tools like Postman, cURL, or your web browser to interact with the endpoints listed above.
```
