# HandsMen Threads Project

A comprehensive e-commerce platform for HandsMen Threads featuring custom applications, inventory management, order processing, and customer relationship management.

## � Quick Links

- **🌐 Live Salesforce Platform**: [View HandsMen Threads Customer Management](https://orgfarm-08986c0bf1-dev-ed.develop.lightning.force.com/lightning/o/HandsMen_Customer__c/list?filterName=__Recent)
- **:octocat: GitHub Repository**: [GitHub Project](https://github.com/Buduthaharishreddy/Handsmen-Threads-project)

---

## �📋 Table of Contents

- [Features](#features)
- [Project Overview](#project-overview)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Project Structure](#project-structure)
- [Key Features & Workflows](#key-features--workflows)
- [Screenshots](#screenshots)
- [Technical Details](#technical-details)
- [Contributing](#contributing)
- [Contact](#contact)

---

## ✨ Features

✅ **Custom Customer Management** - Personalized customer profiles with validation rules
✅ **Product Inventory System** - Complete inventory management with stock tracking
✅ **Order Processing** - End-to-end order management with confirmation workflows
✅ **Email Notifications** - Automated emails for orders, alerts, and updates
✅ **Stock Deduction Triggers** - Automatic inventory updates on order placement
✅ **Loyalty Program** - Customer loyalty status tracking and updates
✅ **Low Stock Alerts** - Real-time notifications for low inventory items
✅ **Email Validation** - Customer email validation rules
✅ **Custom Objects & Fields** - Flexible data modeling for business needs

---

## 📊 Project Overview

HandsMen Threads is a complete e-commerce solution built with enterprise-grade features. The platform manages:
- Customer lifecycle from signup to repeat purchases
- Product catalog with detailed specifications
- Real-time inventory management
- Order fulfillment with automated confirmations
- Customer loyalty and engagement programs

---

## 🔧 Prerequisites

Before you begin, ensure you have the following:

- **Salesforce Org** - An active Salesforce environment (Developer/Sandbox/Production)
- **Git** - Version control system installed
- **Administrator Access** - Salesforce org admin rights for deployment
- **Metadata API** - Understanding of Salesforce metadata components

---

## 📥 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Buduthaharishreddy/Handsmen-Threads-project.git
cd "HandsMen Threads"
```

### Step 2: Project Structure

The project includes:
- **Source Code Files** - Apex triggers and custom logic
- **Documentation** - Detailed project documentation
- **Project Screenshots** - Visual reference of UI and workflows

### Step 3: Deploy to Salesforce

#### Option A: Using Salesforce CLI (Recommended)

```bash
# Authenticate with your Salesforce org
sfdx auth:web:login -a handsmen-threads-org

# Deploy the metadata
sfdx force:source:deploy -p "source code" -u handsmen-threads-org
```

#### Option B: Using Change Set
1. Log in to your Salesforce organization
2. Navigate to Setup → Outbound Change Sets
3. Create a new change set
4. Add components from the source code folder
5. Upload and deploy to target org

### Step 4: Verify Deployment

After deployment, verify the following components are active:
- ✓ Custom Objects (Customer, Products, Orders)
- ✓ Custom Fields and Relationships
- ✓ Validation Rules (Email validation)
- ✓ Apex Triggers (Stock Deduction, Order Total Update)
- ✓ Workflows and Flows
- ✓ Email Templates

---

## 📁 Project Structure

```
HandsMen Threads/
├── source code/
│   ├── Stock Deduction Trigger.txt          # Inventory management trigger
│   └── Update order total.txt               # Order total calculation trigger
├── project screenshots/                      # Visual documentation
│   ├── Custom App for HandsMen Threads.png
│   ├── Customer creation...png
│   ├── Products in HandsMen Threads.png
│   ├── Order Confirmation.png
│   └── ... (15+ screenshots)
├── documenterrror/                          # Documentation files
│   ├── HandsMen_Threads_Project_Documentation.pdf
│   └── ... (additional docs)
└── README.md                                 # This file
```

---

## 🔄 Key Features & Workflows

### 1. Customer Creation Workflow
- Sign up with email validation
- Profile customization
- Automatic customer record creation in Salesforce

### 2. Product Management
- Add products to inventory
- Set stock levels and pricing
- Manage product categories

### 3. Order Processing Flow
```
Customer Places Order → Stock Deduction Trigger Fires 
                     → Inventory Updated
                     → Order Total Calculated
                     → Confirmation Email Sent
                     → Customer Notified
```

### 4. Low Stock Alert System
- Monitors inventory levels in real-time
- Triggers automated email alerts
- Notifies administrators

### 5. Loyalty Program
- Tracks customer purchase history
- Updates loyalty status automatically
- Sends personalized offers

### 6. Email Notifications
- Order confirmation emails
- Shipping updates
- Promotional communications
- Low stock alerts

---

## 📸 Screenshots - Key Features

### 🎯 Main Application Dashboard
![Custom App for HandsMen Threads](project%20screenshots/Custom%20App%20for%20HandsMen%20Threads%20.png)
*HandsMen Threads Custom Application - Main Dashboard View*

---

### 👥 Customer Management System
![Customer Creation](project%20screenshots/Customer%20creation%20in%20HandsMen%20Threads.png)
*Customer Creation Interface - Add and manage customer profiles*

---

### 📦 Product Inventory Management
![Products Listing](project%20screenshots/Products%20in%20HandsMen%20Threads.png)
*Products Catalog - View and manage inventory items*

---

### 📋 Order Processing Workflow
![Order Confirmation](project%20screenshots/Order%20Confirmation.png)
*Order Confirmation - Real-time order tracking and management*

---

### 📧 Automated Email Notifications
![Order Confirmation Email](project%20screenshots/Order%20confirmation%20email.png)
*Order Confirmation Email - Automatic customer notifications*

---

### 🔔 Alert System
![Low Stock Alert Flow](project%20screenshots/Low%20stock%20alert%20flow%20.png)
*Low Stock Alert Flow - Automated inventory monitoring and alerts*

---

### 🎯 Sign Up & Registration
![Sign Up Page](project%20screenshots/Sign%20Up%20page.png)
*User Registration Page - Customer onboarding process*

---

## 🛠️ Technical Details

### Apex Triggers

#### Stock Deduction Trigger
- **Purpose**: Automatically deducts stock when an order is placed
- **Event**: On order creation
- **Action**: Updates product inventory quantity

#### Update Order Total Trigger
- **Purpose**: Calculates and updates order totals
- **Event**: On order line item changes
- **Action**: Sums all items and applies taxes/discounts

### Custom Objects

| Object | Purpose | Key Fields |
|--------|---------|-----------|
| **Customer** | Store customer information | Email, Phone, Address, Status |
| **Products** | Product catalog | Name, Price, Stock Quantity, Category |
| **Orders** | Order management | Order Number, Total, Status, Customer Ref |
| **Order Items** | Order line items | Product Ref, Quantity, Unit Price |

### Validation Rules

- **Email Validation**: Ensures valid email format for customers
- **Stock Check**: Prevents overselling of products
- **Required Fields**: Enforces mandatory data entry

---

## 🚀 Quick Start Guide

### For First-Time Users:

1. **Clone Repository** → Download project files
2. **Review Documentation** → Understand business requirements
3. **View Screenshots** → See the working application
4. **Study Source Code** → Learn the trigger logic
5. **Deploy to Org** → Use Salesforce CLI or Change Sets
6. **Test Workflows** → Verify all features work
7. **Configure Email** → Set up email templates and alerts

### For Deployment:

1. Prepare your Salesforce org
2. Review metadata components
3. Deploy using your preferred method
4. Run test cases
5. Train end-users

---

## 🤝 Contributing

To contribute to this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit changes (`git commit -m 'Add YourFeature'`)
4. Push to branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

---

## 📝 Documentation

Comprehensive documentation is available in the `documenterrror/` folder:
- Detailed system requirements
- User guides
- Configuration instructions
- Troubleshooting tips

---

## 📧 Contact

**Developer**: Buduthaharish Reddy  
**Email**: hariii1006@gmail.com  
**GitHub**: [Buduthaharishreddy](https://github.com/Buduthaharishreddy)  
**Project Link**: [Handsmen Threads Project](https://github.com/Buduthaharishreddy/Handsmen-Threads-project)

---

## 📄 License

This project is provided as-is for Salesforce implementation and customization.

---

## 🙏 Acknowledgments

- Salesforce platform and ecosystem
- All team members and contributors
- Documentation and support resources

---

**Last Updated**: May 23, 2026  
**Status**: ✅ Active & Maintained
