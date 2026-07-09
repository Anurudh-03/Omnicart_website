# 🛒 OmniCart — E-Commerce Platform

A full-stack e-commerce platform built with **Spring Boot** (Backend), **React + Vite** (Frontend), and an **H2 In-Memory Database**. OmniCart lets you browse and manage products across multiple categories including Electronics, Laptops, Fashion, Toys, and Cars.

---

## 📁 Project Structure

*   **`ecom-proj-master/`**: Spring Boot backend application handling product catalog APIs, database connections, and image uploads.
*   **`ecom-frontend-5-main/`**: React SPA (Single Page Application) styled with Bootstrap, displaying product listings, detailed views, and categories.

---

## 🚀 Getting Started

Follow these steps to run both services on your local machine:

### 1. Prerequisites
*   **Java**: JDK 21 or higher (fully supports Java 25)
*   **Node.js**: Node 18+ and npm installed

---

### 2. Start the Backend Server (Spring Boot)

1. Open your terminal in the `ecom-proj-master` directory:
   ```bash
   cd ecom-proj-master
   ```
2. Run the application using the Maven wrapper:
   ```bash
   .\mvnw spring-boot:run
   ```
3. The server will start on **`http://localhost:8080`**.
4. **H2 Database Console**:
   *   URL: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
   *   JDBC URL: `jdbc:h2:mem:ecom_db`
   *   User Name: `sa`
   *   Password: *(leave blank)*

---

### 3. Start the Frontend Server (React + Vite)

1. Open a new terminal window in the `ecom-frontend-5-main` directory:
   ```bash
   cd ecom-frontend-5-main
   ```
2. Install the node packages:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. The client will start on **`http://localhost:5173`**. Open this URL in your web browser.

---

## 🛠️ Recent Improvements & Bug Fixes

### Backend
*   **JDK 25 Support**: Resolved compiler crashes (`com.sun.tools.javac.code.TypeTag :: UNKNOWN`) by upgrading Lombok to `1.18.40` and defining compiler annotation processor paths in `pom.xml`.
*   **Database Initializer Corrected**: Renamed the database seeding script to `data.sql` (from `data1.sql`) and corrected the SQL column names (`description`, `product_available`, and `stock_quantity`) to match Hibernate's JPA mappings.
*   **Graceful Image Handling**: Updated `/api/product/{id}/image` endpoint in `ProductController` to return a `404 NOT_FOUND` status instead of throwing a `500 InvalidMediaTypeException` when a product doesn't have an uploaded image.

### Frontend
*   **Branding & Navigation**: Cleaned up external Telusko references and routing links, ensuring the brand logo routes correctly back to the local homepage (`/`).
*   **Dynamic Drawing-Based Placeholders**: Integrated 5 category-specific drawing/sketch style placeholders inside the `public/` folder so products without uploaded images show a clean illustration (Cars, Laptops, Electronics, Fashion, Toys) instead of broken image tags.
