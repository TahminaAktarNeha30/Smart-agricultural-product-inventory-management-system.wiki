# Smart Agricultural Product Inventory Management System

Welcome to the Smart-agricultural-product-inventory-management-system wiki!

A web application to manage farm stock: items, warehouses, suppliers, batches, stock receiving, usage and wastage, FIFO/FEFO dispatch suggestions, distributor orders, and low-stock and expiry alerts. It includes role-based access control with login and logout for the **Farm Manager**, **Warehouse Officer** and **Distributor**.

---

## Course Information

**CSE451: Software Engineering, Section 02, Autumn 2026**
Department of Computer Science & Engineering, Independent University, Bangladesh (IUB)
**Submitted to:** Dr. Md. Mushfique Anwar

---

## Team Members

| No. | Name | ID | Features |
|---|---|---|---|
| 1 | Tahmina Aktar Neha | 2220592 | F1 Item Catalog, F2 Warehouses and Suppliers |
| 2 | Maksuratun Rashmi | 2220871 | F3 Stock Receiving, F4 Stock Levels and Batch View, Login/Logout |
| 3 | Maimuna Akter Tripty | 2221582 | F5 Usage and Wastage, F6 FIFO/FEFO Suggestions |
| 4 | Mehnaj Akter | 2222624 | F7 Distributor Orders and Dispatch, F8 Alerts |

---

## Technology Used

- Node.js (18 or newer), Express and JavaScript
- Layered architecture (presentation, request handling, business logic, data access)
- JSON file storage (`data/db.json`)
- Jest for testing and ESLint for code checking
- GitHub Actions for CI

---

## How to Run

```bash
git clone https://github.com/TahminaAktarNeha30/Smart-agricultural-product-inventory-management-system.git
cd Smart-agricultural-product-inventory-management-system
npm install
npm start
```

Then open `http://localhost:3000/`

### Demo Login Accounts

| Role | Username | Password |
|---|---|---|
| Farm Manager | `manager` | `manager123` |
| Warehouse Officer | `officer` | `officer123` |
| Distributor | `distributor` | `distributor123` |

---

## Project Documentation

| No. | Section | Page |
|---|---|---|
| 1 | Software Requirements Specification (SRS) | [[Software Requirements Specification (SRS)]] |
| 2 | Software Design Specification (SDS) | [[Software Design Specification (SDS)]] |
| 3 | Evidence of Trello and Discord Usage | [[Evidence of Trello and Discord Usage]] |
| 4 | Architectural Pattern | [[Architectural Pattern]] |
| 5 | Coding Standards and Guidelines | [[Coding Standards and Guidelines]] |
| 6 | Source Code Documentation Tool | [[Source Code Documentation Tool]] |
| 7 | UI Design | [[UI Design]] |
| 8 | Nielsen's Usability Heuristics | [[Nielsen's Usability Heuristics]] |
| 9 | Code Review Tools and Findings | [[Code Review Tools and Findings]] |
| 10 | Evidence of Usage of Git | [[Evidence of Usage of Git]] |
| 11 | Unit Testing (Test Coverage and Quality) | [[Unit Testing (Test Coverage and Quality)]] |
| 12 | Individual Team Member Contributions | [[Individual Team Member Contributions]] |
