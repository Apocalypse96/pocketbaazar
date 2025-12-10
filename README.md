# Pocket Bazaar - Mini E-Commerce App

A simple and clean e-commerce mobile application built with React Native and Expo. This app allows users to browse products, add them to cart, and place orders seamlessly.


## Demo Photos - 
<div style="display: flex; flex-wrap: wrap; gap: 10px;">
  <img src="demophotos/pocket1.jpg" alt="Login Screen" width="180" />
  <img src="demophotos/pocket2.jpg" alt="Product List" width="180" />
  <img src="demophotos/pocket3.jpg" alt="Product Details" width="180" />
  <img src="demophotos/pocket4.jpg" alt="Shopping Cart" width="180" />
  <img src="demophotos/pcoket5.jpg" alt="Orders History" width="180" />
</div>


## Features

### User Authentication
- Simple login system with name and password
- User session is saved locally using AsyncStorage
- Automatic redirect to login if user is not authenticated

### Product Browsing
- Browse products from FakeStore API
- Beautiful 2-column grid layout showing product images, titles, and prices
- Tap on any product to view detailed information
- Smooth navigation between screens

### Product Details
- View full product information including:
  - High-quality product image
  - Product title and description
  - Price display
- Quantity selector to choose how many items you want
- Shows current quantity in cart if product is already added
- Add to cart functionality with quantity control
- Quick access to view cart

### Shopping Cart
- View all items added to cart
- See product image, title, and price for each item
- Increase or decrease quantity with +/- buttons
- Remove items from cart
- Real-time total price calculation
- Empty cart message when no items are present
- Easy navigation to checkout

### Checkout Process
- Simple checkout form with:
  - Name field
  - Address field (multiline support)
  - Phone number field
- Form validation to ensure all fields are filled
- Order confirmation after successful checkout
- Cart is automatically cleared after order placement

### Order History
- View all previous orders
- See order details including:
  - Order ID and date
  - Customer information (name, address, phone)
  - Number of items in order
  - Total amount
- Orders are sorted by date (newest first)
- Persistent storage using AsyncStorage

### API Used
- **FakeStore API** - https://fakestoreapi.com/products
  - Provides product data including images, titles, prices, and descriptions

## Getting Started

### Installation

1. Clone the repository or navigate to the project directory

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npx expo start
   ```

## App Flow

1. **Login Screen** - Enter your name and password to access the app
2. **Product List** - Browse available products in a grid layout
3. **Product Details** - View product information and add to cart with quantity
4. **Cart** - Review items, adjust quantities, and proceed to checkout
5. **Checkout** - Fill in delivery details and place order
6. **Orders** - View your order history

## Project Structure

```
app/
├── login.tsx          # Login screen
├── index.tsx          # Product list screen
├── product/
│   └── [id].tsx       # Product details screen
├── cart.tsx           # Shopping cart screen
├── checkout.tsx       # Checkout form screen
├── orders.tsx         # Order history screen
└── _layout.tsx        # Navigation layout
```
