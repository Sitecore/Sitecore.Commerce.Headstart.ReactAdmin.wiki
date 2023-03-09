# Main README include

# Manage Permission
Sitecore Commerce Seller App support Roles and Permissions defined into the Order Cloud Commerce instance. 
All Roles and Permission are defined in: 
```
\src\constants\app-permissions.config.ts
```

## Update Role and Permissions
1. Go to your Sitecore Order Cloud Commerce instance 
2. Click on Security Profile 
3. Create new Security Profile and assign roles
4. Go to Admin User Groups and add a new User Groups (To be able to assign it to any specific user if needed)

The current Admin user has the ```full access``` role. 

# Order Cloud Commerce Demo App 

- Authentication and Authorization
- Order Cloud Demo Dataset (Products, Promotions, Orders, Customers, ...)
	- Commerce Data importer
	- Seeds
- Dashboard
	- Reports (PowerBI Sample or other)
- Product Catalogs
	- Catalogs
		- xp support
	- Categories
		- xp support
	- Product Facets
	- Products
		- xp support
	- Specs
	- Inventory Records
	- Price Schedules
- Orders
	- Orders Listing
	- Line Items (One Supplier)
	- Line Items (Multiple Supplier)
	- Orders Creation (Buyer App)
	- Refund
	- Line Item Refund from CSR
- Promotions
	- General Option
	- Advanced Option Rules
	- Expression Builder
- Cart
- Buyers
	- Buyers
	- User Groups
	- Users
	- Addresses
	- Cost Centers
	- Credit Cards
	- Spending Accounts
	- Approval Rules
- Supliers
	- Suppliers
	- Supplier Users
	- Supplier User Groups
	- Supplier Addresses
- Seller
	- Admin Users
	- Admin User Groups
	- Admin Addresses
	- Locales
- Storefront
	- XM Cloud Landing page (Categories, Products, Cart)

- Marketplace

