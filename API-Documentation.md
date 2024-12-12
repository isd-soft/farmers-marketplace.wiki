#### **Overview**
The Farmers Marketplace provides a robust set of RESTful APIs for interacting with the platform's features. These APIs allow users to manage products, categories, orders, and more. The documentation is auto-generated using **Swagger** for clear, interactive, and up-to-date API references.

---

#### **Access the Swagger UI**
1. Run the Farmers Marketplace backend application.
2. Open your web browser and navigate to:
   ```
   http://<your-backend-url>/swagger-ui.html
   ```
   Replace `<your-backend-url>` with the appropriate host and port (e.g., `http://localhost:8080/swagger-ui/index.html#/` for local development).

---

#### **How to Use the Swagger UI**
- **Interactive API Testing**: Use the "Try it out" feature to execute API calls directly from the browser.
- **Endpoint Details**: View endpoint methods (GET, POST, PUT, DELETE), required parameters, and example responses.

---

#### **Example API Workflow**
1. **Authenticate**:
   - Obtain a JWT token using the `/login` endpoint.
2. **Add a Product**:
   - Use the `/api/products` POST endpoint with the required fields.
3. **Place an Order**:
   - Use the `/api/orders` POST endpoint with product details and quantities.

---

#### **Tips for Developers**
- Always include the JWT token in the `Authorization` header for secured endpoints:
  ```
  Authorization: bearerAuth  (http, Bearer) <your-token>
  ```
- Use the provided schemas in Swagger to ensure the correct structure for requests.
- Validate API responses using the HTTP status codes detailed in the Swagger documentation.

---

#### **API Security**
All API endpoints are secured using **JWT-based authentication**. Ensure proper token management and role-based access control for sensitive operations.

---

#### **Screenshots and Examples**
- **Category Creation Example**

The screenshot below demonstrates how to use the Swagger UI to create a new category. By selecting the POST /category endpoint, you can input the required details for the category in the request body and execute the API call directly.

Steps to Use:

1. Navigate to the POST /category endpoint in the Swagger UI.

![Screenshot_14](https://github.com/user-attachments/assets/e472083d-4664-45b6-a745-3b1c803af0a7)

2. Click the "Try it out" button to enable editing.
3. Fill in the request body with the required data (e.g., category name and description).
4. Click "Execute" to send the request.

![Screenshot_12](https://github.com/user-attachments/assets/940d3ecd-186e-4425-b5ad-c2394d88eec3)

5. Review the response details, which confirm the category's successful creation or show an error if any issues arise.

![Screenshot_13](https://github.com/user-attachments/assets/1dec31c5-9486-4ca2-a9d1-1c8a1de6cb17)