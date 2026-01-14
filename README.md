<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FreshFruit Express - Premium Fruit Delivery</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        :root {
            --primary: #4CAF50;
            --primary-light: #81C784;
            --primary-dark: #388E3C;
            --secondary: #FF9800;
            --secondary-light: #FFB74D;
            --secondary-dark: #F57C00;
            --dark: #2E7D32;
            --light: #F1F8E9;
            --text: #333;
            --white: #fff;
            --gray: #f5f5f5;
            --shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
            --transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        body {
            background-color: var(--gray);
            color: var(--text);
            line-height: 1.6;
            overflow-x: hidden;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header Styles */
        header {
            background-color: var(--white);
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 1000;
            transform: translateY(0);
            transition: var(--transition);
        }

        header.scrolled {
            transform: translateY(-10px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            animation: slideDown 0.8s ease;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            transition: var(--transition);
        }

        .logo:hover {
            transform: scale(1.05);
        }

        .logo i {
            color: var(--primary);
            font-size: 28px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-5px);
            }
        }

        .logo h1 {
            font-size: 24px;
            color: var(--dark);
            font-weight: 700;
        }

        .logo span {
            color: var(--secondary);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }

        nav a {
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            position: relative;
            padding: 5px 0;
            transition: var(--transition);
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: var(--transition);
        }

        nav a:hover {
            color: var(--primary);
        }

        nav a:hover::after {
            width: 100%;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .search-box {
            display: flex;
            align-items: center;
            background: var(--light);
            border-radius: 30px;
            padding: 8px 15px;
            transition: var(--transition);
        }

        .search-box:focus-within {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .search-box input {
            border: none;
            background: transparent;
            outline: none;
            width: 180px;
            transition: var(--transition);
        }

        .cart-icon {
            position: relative;
            cursor: pointer;
            transition: var(--transition);
        }

        .cart-icon:hover {
            transform: scale(1.1);
        }

        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background: var(--secondary);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.1);
            }
            100% {
                transform: scale(1);
            }
        }

        .user-actions a {
            text-decoration: none;
            color: var(--text);
            margin-left: 15px;
            transition: var(--transition);
        }

        .user-actions a:hover {
            color: var(--primary);
            transform: translateY(-3px);
        }

        .mobile-menu {
            display: none;
            font-size: 24px;
            cursor: pointer;
            transition: var(--transition);
        }

        .mobile-menu:hover {
            color: var(--primary);
            transform: rotate(90deg);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.5)), url('https://images.unsplash.com/photo-1619566636858-adf3ef46400b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: white;
            padding: 150px 0;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, var(--primary-dark), var(--secondary-dark));
            opacity: 0.3;
            z-index: 1;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            animation: fadeInUp 1s ease;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero h2 {
            font-size: 48px;
            margin-bottom: 20px;
            font-weight: 700;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.3);
        }

        .hero p {
            font-size: 20px;
            max-width: 700px;
            margin: 0 auto 30px;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
        }

        .btn {
            display: inline-block;
            background: var(--primary);
            color: white;
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: 0.5s;
        }

        .btn:hover::before {
            left: 100%;
        }

        .btn:hover {
            background: var(--dark);
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        .btn-secondary {
            background: var(--secondary);
        }

        .btn-secondary:hover {
            background: var(--secondary-dark);
        }

        /* Categories Section */
        .section-title {
            text-align: center;
            margin: 80px 0 50px;
            font-size: 36px;
            color: var(--dark);
            position: relative;
            animation: fadeIn 1s ease;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--primary);
            border-radius: 2px;
        }

        .categories {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 80px;
        }

        .category-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            cursor: pointer;
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease forwards;
        }

        .category-card:nth-child(1) {
            animation-delay: 0.1s;
        }
        .category-card:nth-child(2) {
            animation-delay: 0.2s;
        }
        .category-card:nth-child(3) {
            animation-delay: 0.3s;
        }
        .category-card:nth-child(4) {
            animation-delay: 0.4s;
        }

        .category-card:hover {
            transform: translateY(-15px) scale(1.03);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .category-img {
            height: 200px;
            background-size: cover;
            background-position: center;
            transition: var(--transition);
        }

        .category-card:hover .category-img {
            transform: scale(1.1);
        }

        .category-content {
            padding: 25px;
            text-align: center;
        }

        .category-content h3 {
            margin-bottom: 10px;
            color: var(--dark);
            font-size: 22px;
        }

        /* Products Section */
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
            margin-bottom: 80px;
        }

        .product-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease forwards;
        }

        .product-card:nth-child(1) {
            animation-delay: 0.1s;
        }
        .product-card:nth-child(2) {
            animation-delay: 0.2s;
        }
        .product-card:nth-child(3) {
            animation-delay: 0.3s;
        }
        .product-card:nth-child(4) {
            animation-delay: 0.4s;
        }

        .product-card:hover {
            transform: translateY(-10px) scale(1.02);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .product-img {
            height: 220px;
            background-size: cover;
            background-position: center;
            transition: var(--transition);
        }

        .product-card:hover .product-img {
            transform: scale(1.1);
        }

        .product-content {
            padding: 25px;
        }

        .product-title {
            font-size: 20px;
            margin-bottom: 10px;
            color: var(--dark);
            font-weight: 600;
        }

        .product-price {
            font-size: 22px;
            font-weight: bold;
            color: var(--primary);
            margin-bottom: 20px;
        }

        .product-actions {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .quantity {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .quantity button {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            border: none;
            background: var(--light);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
            font-weight: bold;
        }

        .quantity button:hover {
            background: var(--primary);
            color: white;
            transform: scale(1.1);
        }

        .quantity span {
            font-weight: bold;
            font-size: 18px;
            min-width: 30px;
            text-align: center;
        }

        /* Cart Sidebar */
        .cart-sidebar {
            position: fixed;
            top: 0;
            right: -450px;
            width: 400px;
            height: 100vh;
            background: white;
            box-shadow: -5px 0 25px rgba(0, 0, 0, 0.15);
            transition: var(--transition);
            z-index: 2000;
            padding: 25px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
        }

        .cart-sidebar.active {
            right: 0;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 2px solid var(--light);
        }

        .close-cart {
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            color: #777;
            transition: var(--transition);
        }

        .close-cart:hover {
            color: var(--primary);
            transform: rotate(90deg);
        }

        .cart-items {
            margin-bottom: 20px;
            flex-grow: 1;
        }

        .cart-item {
            display: flex;
            gap: 15px;
            padding: 15px 0;
            border-bottom: 1px solid #eee;
            animation: slideInRight 0.5s ease;
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .cart-item-img {
            width: 80px;
            height: 80px;
            border-radius: 10px;
            background-size: cover;
            background-position: center;
            flex-shrink: 0;
        }

        .cart-item-details {
            flex: 1;
        }

        .cart-item-title {
            font-weight: 600;
            margin-bottom: 5px;
            font-size: 16px;
        }

        .cart-item-price {
            color: var(--primary);
            font-weight: bold;
            font-size: 18px;
        }

        .cart-item-actions {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 10px;
        }

        .remove-item {
            color: #ff5252;
            background: none;
            border: none;
            cursor: pointer;
            transition: var(--transition);
        }

        .remove-item:hover {
            transform: scale(1.2);
        }

        .cart-total {
            font-size: 24px;
            font-weight: bold;
            text-align: right;
            margin: 20px 0;
            padding-top: 20px;
            border-top: 2px solid var(--light);
        }

        .checkout-btn {
            width: 100%;
            padding: 15px;
            font-size: 18px;
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 70px 0 20px;
            position: relative;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            font-size: 22px;
            margin-bottom: 25px;
            position: relative;
            padding-bottom: 15px;
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 50px;
            height: 3px;
            background: var(--secondary);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 12px;
            transition: var(--transition);
        }

        .footer-links li:hover {
            transform: translateX(5px);
        }

        .footer-links a {
            color: #ddd;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--secondary);
        }

        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: var(--transition);
        }

        .social-icons a:hover {
            background: var(--secondary);
            transform: translateY(-5px);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 14px;
        }

        /* Auth Modal Styles */
        .auth-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 3000;
            opacity: 0;
            visibility: hidden;
            transition: all 0.5s ease;
        }

        .auth-modal.active {
            opacity: 1;
            visibility: visible;
        }

        .auth-container {
            background: white;
            border-radius: 20px;
            width: 90%;
            max-width: 450px;
            overflow: hidden;
            transform: translateY(-50px) scale(0.9);
            transition: transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
        }

        .auth-modal.active .auth-container {
            transform: translateY(0) scale(1);
        }

        .auth-tabs {
            display: flex;
            background: var(--light);
        }

        .auth-tab {
            flex: 1;
            padding: 18px;
            text-align: center;
            background: transparent;
            border: none;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .auth-tab::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.5), transparent);
            transition: 0.5s;
        }

        .auth-tab:hover::before {
            left: 100%;
        }

        .auth-tab.active {
            background: var(--primary);
            color: white;
        }

        .auth-form {
            padding: 35px;
            display: none;
            animation: fadeIn 0.5s ease;
        }

        .auth-form.active {
            display: block;
        }

        .form-group {
            margin-bottom: 25px;
            position: relative;
        }

        .form-group label {
            display: block;
            margin-bottom: 10px;
            font-weight: 500;
            color: var(--dark);
        }

        .form-group input {
            width: 100%;
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            font-size: 16px;
            transition: var(--transition);
        }

        .form-group input:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.2);
            transform: translateY(-2px);
        }

        .auth-btn {
            width: 100%;
            padding: 16px;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .auth-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: 0.5s;
        }

        .auth-btn:hover::before {
            left: 100%;
        }

        .auth-btn:hover {
            background: var(--dark);
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        .auth-footer {
            text-align: center;
            margin-top: 25px;
            font-size: 15px;
        }

        .auth-footer a {
            color: var(--primary);
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
        }

        .auth-footer a:hover {
            color: var(--dark);
            text-decoration: underline;
        }

        .close-modal {
            position: absolute;
            top: 25px;
            right: 25px;
            background: none;
            border: none;
            color: white;
            font-size: 28px;
            cursor: pointer;
            transition: var(--transition);
            z-index: 10;
        }

        .close-modal:hover {
            color: var(--secondary);
            transform: rotate(90deg);
        }

        /* Login Required Overlay */
        .login-required {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: white;
            border-radius: 15px;
            opacity: 0;
            visibility: hidden;
            transition: var(--transition);
            z-index: 5;
        }

        .product-card:hover .login-required {
            opacity: 1;
            visibility: visible;
        }

        .cart-disabled {
            pointer-events: none;
            opacity: 0.7;
            position: relative;
        }

        .cart-disabled::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.5);
            border-radius: 15px;
            z-index: 1;
        }

        /* Dashboard Styles */
        .dashboard {
            display: none;
            min-height: 100vh;
        }

        .dashboard-header {
            background: white;
            box-shadow: var(--shadow);
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .dashboard-nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .dashboard-profile {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .profile-img {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 18px;
            transition: var(--transition);
        }

        .profile-img:hover {
            transform: scale(1.1);
        }

        .dashboard-content {
            padding: 40px 0;
        }

        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }

        .dashboard-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: var(--shadow);
            transition: var(--transition);
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease forwards;
        }

        .dashboard-card:nth-child(1) { animation-delay: 0.1s; }
        .dashboard-card:nth-child(2) { animation-delay: 0.2s; }
        .dashboard-card:nth-child(3) { animation-delay: 0.3s; }
        .dashboard-card:nth-child(4) { animation-delay: 0.4s; }

        .dashboard-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .card-header h3 {
            color: var(--dark);
            font-size: 20px;
        }

        .card-icon {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            background: var(--light);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 22px;
        }

        .card-value {
            font-size: 32px;
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 10px;
        }

        .card-description {
            color: #666;
            font-size: 14px;
        }

        .fruit-management {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease forwards;
            animation-delay: 0.5s;
        }

        .management-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }

        .management-header h2 {
            color: var(--dark);
        }

        .fruit-table {
            width: 100%;
            border-collapse: collapse;
        }

        .fruit-table th, .fruit-table td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }

        .fruit-table th {
            background: var(--light);
            color: var(--dark);
            font-weight: 600;
        }

        .fruit-table tr:hover {
            background: #f9f9f9;
        }

        .status {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }

        .status.in-stock {
            background: #E8F5E9;
            color: var(--primary);
        }

        .status.low-stock {
            background: #FFF3E0;
            color: var(--secondary);
        }

        .status.out-of-stock {
            background: #FFEBEE;
            color: #f44336;
        }

        .action-btn {
            padding: 8px 15px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            transition: var(--transition);
            font-weight: 500;
        }

        .action-btn.edit {
            background: var(--primary-light);
            color: var(--primary-dark);
        }

        .action-btn.delete {
            background: #FFEBEE;
            color: #f44336;
        }

        .action-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
        }

        /* Customer Order Section */
        .customer-orders {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease forwards;
            animation-delay: 0.6s;
        }

        .order-card {
            background: var(--light);
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            transition: var(--transition);
        }

        .order-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }

        .order-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .order-id {
            font-weight: 600;
            color: var(--dark);
        }

        .order-date {
            color: #666;
            font-size: 14px;
        }

        .order-status {
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }

        .status-pending {
            background: #FFF3E0;
            color: var(--secondary);
        }

        .status-processing {
            background: #E3F2FD;
            color: #2196F3;
        }

        .status-delivered {
            background: #E8F5E9;
            color: var(--primary);
        }

        .order-items {
            margin-bottom: 15px;
        }

        .order-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
        }

        .order-total {
            font-weight: 600;
            color: var(--dark);
            text-align: right;
            border-top: 1px solid #ddd;
            padding-top: 10px;
        }

        /* Checkout Form */
        .checkout-form {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: var(--shadow);
            margin-bottom: 40px;
            opacity: 0;
            transform: translateY(30px);
            animation: fadeInUp 0.8s ease forwards;
            animation-delay: 0.7s;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 20px;
        }

        .payment-options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }

        .payment-option {
            border: 2px solid #ddd;
            border-radius: 10px;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            transition: var(--transition);
        }

        .payment-option.selected {
            border-color: var(--primary);
            background: var(--light);
        }

        .payment-option i {
            font-size: 24px;
            margin-bottom: 10px;
            color: var(--primary);
        }

        /* Floating Animation */
        .floating {
            animation: floating 3s ease-in-out infinite;
        }

        @keyframes floating {
            0% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-10px);
            }
            100% {
                transform: translateY(0);
            }
        }

        /* Responsive Styles */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 36px;
            }
            
            .hero p {
                font-size: 18px;
            }
            
            .section-title {
                font-size: 30px;
            }
        }

        @media (max-width: 768px) {
            nav {
                display: none;
            }
            
            .mobile-menu {
                display: block;
            }
            
            .header-actions {
                gap: 15px;
            }
            
            .search-box input {
                width: 120px;
            }
            
            .cart-sidebar {
                width: 320px;
            }
            
            .hero {
                padding: 100px 0;
            }
            
            .dashboard-grid {
                grid-template-columns: 1fr;
            }
            
            .fruit-table {
                display: block;
                overflow-x: auto;
            }
            
            .form-row {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 576px) {
            .hero {
                padding: 80px 0;
            }
            
            .hero h2 {
                font-size: 28px;
            }
            
            .hero p {
                font-size: 16px;
            }
            
            .section-title {
                font-size: 26px;
                margin: 60px 0 40px;
            }
            
            .cart-sidebar {
                width: 100%;
            }
            
            .auth-container {
                width: 95%;
            }
            
            .products, .categories {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Landing Page -->
    <div id="landingPage">
        <!-- Header -->
        <header>
            <div class="container">
                <div class="header-content">
                    <div class="logo">
                        <i class="fas fa-apple-alt floating"></i>
                        <h1>Fresh<span>Fruit</span> Express</h1>
                    </div>
                    
                    <nav>
                        <ul>
                            <li><a href="#" class="active">Home</a></li>
                            <li><a href="#">Shop</a></li>
                            <li><a href="#">Categories</a></li>
                            <li><a href="#">Deals</a></li>
                            <li><a href="#">About</a></li>
                            <li><a href="#">Contact</a></li>
                        </ul>
                    </nav>
                    
                    <div class="header-actions">
                        <div class="search-box">
                            <i class="fas fa-search"></i>
                            <input type="text" placeholder="Search fruits...">
                        </div>
                        
                        <div class="cart-icon cart-disabled" id="cartIcon">
                            <i class="fas fa-shopping-cart"></i>
                            <div class="cart-count">0</div>
                        </div>
                        
                        <div class="user-actions">
                            <a href="#" id="loginBtn"><i class="fas fa-user"></i></a>
                        </div>
                        
                        <div class="mobile-menu">
                            <i class="fas fa-bars"></i>
                        </div>
                    </div>
                </div>
            </div>
        </header>

        <!-- Hero Section -->
        <section class="hero">
            <div class="container">
                <div class="hero-content">
                    <h2>Fresh Fruits Delivered to Your Doorstep</h2>
                    <p>Enjoy the freshest, highest quality fruits with our fast delivery service. We source directly from local farms to bring you nature's best.</p>
                    <a href="#" class="btn" id="shopNowBtn">Shop Now</a>
                    <a href="#" class="btn btn-secondary" id="weeklyDealsBtn">Weekly Deals</a>
                </div>
            </div>
        </section>

        <!-- Categories Section -->
        <section class="container">
            <h2 class="section-title">Shop by Category</h2>
            <div class="categories">
                <div class="category-card">
                    <div class="category-img" style="background-image: url('https://images.unsplash.com/photo-1610832958506-aa56368176cf?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80');"></div>
                    <div class="category-content">
                        <h3>Tropical Fruits</h3>
                        <p>Mangoes, Pineapples, Bananas</p>
                    </div>
                </div>
                
                <div class="category-card">
                    <div class="category-img" style="background-image: url('https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1974&q=80');"></div>
                    <div class="category-content">
                        <h3>Berries</h3>
                        <p>Strawberries, Blueberries, Raspberries</p>
                    </div>
                </div>
                
                <div class="category-card">
                    <div class="category-img" style="background-image: url('https://images.unsplash.com/photo-1571771894821-ce9b6c11b08e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2080&q=80');"></div>
                    <div class="category-content">
                        <h3>Citrus Fruits</h3>
                        <p>Oranges, Lemons, Grapefruits</p>
                    </div>
                </div>
                
                <div class="category-card">
                    <div class="category-img" style="background-image: url('https://images.unsplash.com/photo-1574856344991-aaa31b6f4ce3?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2069&q=80');"></div>
                    <div class="category-content">
                        <h3>Seasonal Fruits</h3>
                        <p>Apples, Pears, Peaches</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Products Section -->
        <section class="container">
            <div class="products">
                <!-- Product 1 -->
                <div class="product-card">
                    <div class="product-img" style="background-image: url('https://images.unsplash.com/photo-1571771894821-ce9b6c11b08e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2080&q=80');"></div>
                    <div class="product-content">
                        <h3 class="product-title">Fresh Oranges</h3>
                        <p class="product-description">Sweet and juicy oranges, perfect for your daily vitamin C intake.</p>
                        <div class="product-price">$4.99/kg</div>
                        <div class="product-actions">
                            <div class="quantity">
                                <button class="minus">-</button>
                                <span>1</span>
                                <button class="plus">+</button>
                            </div>
                            <button class="btn add-to-cart cart-disabled">Add to Cart</button>
                        </div>
                    </div>
                    <div class="login-required">
                        <i class="fas fa-lock fa-3x floating"></i>
                        <p>Please login to add items to cart</p>
                    </div>
                </div>
                
                <!-- Product 2 -->
                <div class="product-card">
                    <div class="product-img" style="background-image: url('https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1974&q=80');"></div>
                    <div class="product-content">
                        <h3 class="product-title">Strawberries</h3>
                        <p class="product-description">Fresh, red strawberries, perfect for desserts or snacking.</p>
                        <div class="product-price">$6.99/kg</div>
                        <div class="product-actions">
                            <div class="quantity">
                                <button class="minus">-</button>
                                <span>1</span>
                                <button class="plus">+</button>
                            </div>
                            <button class="btn add-to-cart cart-disabled">Add to Cart</button>
                        </div>
                    </div>
                    <div class="login-required">
                        <i class="fas fa-lock fa-3x floating"></i>
                        <p>Please login to add items to cart</p>
                    </div>
                </div>
                
                <!-- Product 3 -->
                <div class="product-card">
                    <div class="product-img" style="background-image: url('https://images.unsplash.com/photo-1610832958506-aa56368176cf?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80');"></div>
                    <div class="product-content">
                        <h3 class="product-title">Mangoes</h3>
                        <p class="product-description">Sweet and aromatic mangoes, perfect for smoothies or eating fresh.</p>
                        <div class="product-price">$7.99/kg</div>
                        <div class="product-actions">
                            <div class="quantity">
                                <button class="minus">-</button>
                                <span>1</span>
                                <button class="plus">+</button>
                            </div>
                            <button class="btn add-to-cart cart-disabled">Add to Cart</button>
                        </div>
                    </div>
                    <div class="login-required">
                        <i class="fas fa-lock fa-3x floating"></i>
                        <p>Please login to add items to cart</p>
                    </div>
                </div>
                
                <!-- Product 4 -->
                <div class="product-card">
                    <div class="product-img" style="background-image: url('https://images.unsplash.com/photo-1574856344991-aaa31b6f4ce3?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2069&q=80');"></div>
                    <div class="product-content">
                        <h3 class="product-title">Apples</h3>
                        <p class="product-description">Crisp and refreshing apples, great for snacking or baking.</p>
                        <div class="product-price">$3.99/kg</div>
                        <div class="product-actions">
                            <div class="quantity">
                                <button class="minus">-</button>
                                <span>1</span>
                                <button class="plus">+</button>
                            </div>
                            <button class="btn add-to-cart cart-disabled">Add to Cart</button>
                        </div>
                    </div>
                    <div class="login-required">
                        <i class="fas fa-lock fa-3x floating"></i>
                        <p>Please login to add items to cart</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Cart Sidebar -->
        <div class="cart-sidebar" id="cartSidebar">
            <div class="cart-header">
                <h2>Your Cart</h2>
                <button class="close-cart" id="closeCart">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            
            <div class="cart-items">
                <p id="emptyCartMessage">Your cart is empty. Please login to add items.</p>
                <!-- Cart items will be added here dynamically -->
            </div>
            
            <div class="cart-total">
                Total: $0.00
            </div>
            
            <button class="btn checkout-btn cart-disabled" id="checkoutBtn">Proceed to Checkout</button>
        </div>

        <!-- Auth Modal -->
        <div class="auth-modal" id="authModal">
            <button class="close-modal" id="closeModal">
                <i class="fas fa-times"></i>
            </button>
            <div class="auth-container">
                <div class="auth-tabs">
                    <button class="auth-tab active" data-tab="login">Login</button>
                    <button class="auth-tab" data-tab="register">Register</button>
                </div>
                
                <div class="auth-form active" id="loginForm">
                    <h2 style="text-align: center; margin-bottom: 20px; color: var(--dark);">Welcome Back!</h2>
                    <p style="text-align: center; margin-bottom: 25px; color: #666;">Sign in to your account to continue shopping.</p>
                    
                    <form id="loginFormData">
                        <div class="form-group">
                            <label for="loginEmail">Email Address</label>
                            <input type="email" id="loginEmail" placeholder="Enter your email" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="loginPassword">Password</label>
                            <input type="password" id="loginPassword" placeholder="Enter your password" required>
                        </div>
                        
                        <button type="submit" class="auth-btn">Sign In</button>
                    </form>
                    
                    <div class="auth-footer">
                        <p>Don't have an account? <a href="#" id="switchToRegister">Sign Up</a></p>
                    </div>
                </div>
                
                <div class="auth-form" id="registerForm">
                    <h2 style="text-align: center; margin-bottom: 20px; color: var(--dark);">Create Account</h2>
                    <p style="text-align: center; margin-bottom: 25px; color: #666;">Sign up to start your fruit shopping journey.</p>
                    
                    <form id="registerFormData">
                        <div class="form-group">
                            <label for="registerName">Full Name</label>
                            <input type="text" id="registerName" placeholder="Enter your full name" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="registerEmail">Email Address</label>
                            <input type="email" id="registerEmail" placeholder="Enter your email" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="registerPassword">Password</label>
                            <input type="password" id="registerPassword" placeholder="Create a password" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="registerConfirmPassword">Confirm Password</label>
                            <input type="password" id="registerConfirmPassword" placeholder="Confirm your password" required>
                        </div>
                        
                        <button type="submit" class="auth-btn">Create Account</button>
                    </form>
                    
                    <div class="auth-footer">
                        <p>Already have an account? <a href="#" id="switchToLogin">Sign In</a></p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <footer>
            <div class="container">
                <div class="footer-content">
                    <div class="footer-column">
                        <h3>FreshFruit Express</h3>
                        <p>We deliver the freshest fruits directly from local farms to your doorstep. Quality and freshness guaranteed.</p>
                        <div class="social-icons">
                            <a href="#"><i class="fab fa-facebook-f"></i></a>
                            <a href="#"><i class="fab fa-twitter"></i></a>
                            <a href="#"><i class="fab fa-instagram"></i></a>
                            <a href="#"><i class="fab fa-pinterest"></i></a>
                        </div>
                    </div>
                    
                    <div class="footer-column">
                        <h3>Quick Links</h3>
                        <ul class="footer-links">
                            <li><a href="#">Home</a></li>
                            <li><a href="#">Shop</a></li>
                            <li><a href="#">About Us</a></li>
                            <li><a href="#">Contact</a></li>
                            <li><a href="#">FAQ</a></li>
                        </ul>
                    </div>
                    
                    <div class="footer-column">
                        <h3>Customer Service</h3>
                        <ul class="footer-links">
                            <li><a href="#">My Account</a></li>
                            <li><a href="#">Order Tracking</a></li>
                            <li><a href="#">Wishlist</a></li>
                            <li><a href="#">Terms & Conditions</a></li>
                            <li><a href="#">Return Policy</a></li>
                        </ul>
                    </div>
                    
                    <div class="footer-column">
                        <h3>Contact Us</h3>
                        <ul class="footer-links">
                            <li><i class="fas fa-map-marker-alt"></i> 123 Fruit Street, City, Country</li>
                            <li><i class="fas fa-phone"></i> +1 234 567 8900</li>
                            <li><i class="fas fa-envelope"></i> info@freshfruitexpress.com</li>
                        </ul>
                    </div>
                </div>
                
                <div class="copyright">
                    <p>&copy; 2023 FreshFruit Express. All rights reserved.</p>
                </div>
            </div>
        </footer>
    </div>

    <!-- Dashboard Page (Shown after login) -->
    <div class="dashboard" id="dashboardPage">
        <div class="dashboard-header">
            <div class="container">
                <div class="dashboard-nav">
                    <div class="logo">
                        <i class="fas fa-apple-alt"></i>
                        <h1>Fresh<span>Fruit</span> Express</h1>
                    </div>
                    
                    <div class="dashboard-profile">
                        <div class="profile-img" id="userInitial">U</div>
                        <div>
                            <div id="userName">User Name</div>
                            <a href="#" id="logoutBtn" style="color: var(--primary); text-decoration: none; font-size: 14px;">Logout</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="dashboard-content">
            <div class="container">
                <h2 class="section-title">Fruit Management Dashboard</h2>
                
                <!-- Dashboard Stats -->
                <div class="dashboard-grid">
                    <div class="dashboard-card">
                        <div class="card-header">
                            <h3>Total Fruits</h3>
                            <div class="card-icon">
                                <i class="fas fa-apple-alt"></i>
                            </div>
                        </div>
                        <div class="card-value" id="totalFruits">24</div>
                        <div class="card-description">Available fruit varieties in inventory</div>
                    </div>
                    
                    <div class="dashboard-card">
                        <div class="card-header">
                            <h3>Orders Today</h3>
                            <div class="card-icon">
                                <i class="fas fa-shopping-cart"></i>
                            </div>
                        </div>
                        <div class="card-value" id="todayOrders">18</div>
                        <div class="card-description">Fruit orders placed today</div>
                    </div>
                    
                    <div class="dashboard-card">
                        <div class="card-header">
                            <h3>Revenue</h3>
                            <div class="card-icon">
                                <i class="fas fa-dollar-sign"></i>
                            </div>
                        </div>
                        <div class="card-value" id="totalRevenue">$1,240</div>
                        <div class="card-description">Total revenue from fruit sales</div>
                    </div>
                    
                    <div class="dashboard-card">
                        <div class="card-header">
                            <h3>Low Stock</h3>
                            <div class="card-icon">
                                <i class="fas fa-exclamation-triangle"></i>
                            </div>
                        </div>
                        <div class="card-value" id="lowStock">5</div>
                        <div class="card-description">Fruits running low in inventory</div>
                    </div>
                </div>
                
                <!-- Fruit Management Table -->
                <div class="fruit-management">
                    <div class="management-header">
                        <h2>Fruit Inventory</h2>
                        <button class="btn" id="addFruitBtn">
                            <i class="fas fa-plus"></i> Add New Fruit
                        </button>
                    </div>
                    
                    <table class="fruit-table">
                        <thead>
                            <tr>
                                <th>Fruit Name</th>
                                <th>Category</th>
                                <th>Price</th>
                                <th>Stock</th>
                                <th>Status</th>
                                <th>Actions</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>Fresh Oranges</td>
                                <td>Citrus</td>
                                <td>$4.99/kg</td>
                                <td>150 kg</td>
                                <td><span class="status in-stock">In Stock</span></td>
                                <td>
                                    <button class="action-btn edit">Edit</button>
                                    <button class="action-btn delete">Delete</button>
                                </td>
                            </tr>
                            <tr>
                                <td>Strawberries</td>
                                <td>Berries</td>
                                <td>$6.99/kg</td>
                                <td>25 kg</td>
                                <td><span class="status low-stock">Low Stock</span></td>
                                <td>
                                    <button class="action-btn edit">Edit</button>
                                    <button class="action-btn delete">Delete</button>
                                </td>
                            </tr>
                            <tr>
                                <td>Mangoes</td>
                                <td>Tropical</td>
                                <td>$7.99/kg</td>
                                <td>80 kg</td>
                                <td><span class="status in-stock">In Stock</span></td>
                                <td>
                                    <button class="action-btn edit">Edit</button>
                                    <button class="action-btn delete">Delete</button>
                                </td>
                            </tr>
                            <tr>
                                <td>Apples</td>
                                <td>Seasonal</td>
                                <td>$3.99/kg</td>
                                <td>200 kg</td>
                                <td><span class="status in-stock">In Stock</span></td>
                                <td>
                                    <button class="action-btn edit">Edit</button>
                                    <button class="action-btn delete">Delete</button>
                                </td>
                            </tr>
                            <tr>
                                <td>Bananas</td>
                                <td>Tropical</td>
                                <td>$2.99/kg</td>
                                <td>0 kg</td>
                                <td><span class="status out-of-stock">Out of Stock</span></td>
                                <td>
                                    <button class="action-btn edit">Edit</button>
                                    <button class="action-btn delete">Delete</button>
                                </td>
                            </tr>
                            <tr>
                                <td>Grapes</td>
                                <td>Berries</td>
                                <td>$5.99/kg</td>
                                <td>40 kg</td>
                                <td><span class="status in-stock">In Stock</span></td>
                                <td>
                                    <button class="action-btn edit">Edit</button>
                                    <button class="action-btn delete">Delete</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                
                <!-- Customer Orders Section -->
                <div class="customer-orders">
                    <div class="management-header">
                        <h2>Customer Orders</h2>
                        <button class="btn" id="refreshOrdersBtn">
                            <i class="fas fa-sync-alt"></i> Refresh
                        </button>
                    </div>
                    
                    <div class="order-card">
                        <div class="order-header">
                            <div class="order-id">Order #ORD-001</div>
                            <div class="order-date">Oct 15, 2023</div>
                            <div class="order-status status-pending">Pending</div>
                        </div>
                        <div class="order-items">
                            <div class="order-item">
                                <span>Fresh Oranges (2 kg)</span>
                                <span>$9.98</span>
                            </div>
                            <div class="order-item">
                                <span>Strawberries (1 kg)</span>
                                <span>$6.99</span>
                            </div>
                        </div>
                        <div class="order-total">Total: $16.97</div>
                    </div>
                    
                    <div class="order-card">
                        <div class="order-header">
                            <div class="order-id">Order #ORD-002</div>
                            <div class="order-date">Oct 14, 2023</div>
                            <div class="order-status status-processing">Processing</div>
                        </div>
                        <div class="order-items">
                            <div class="order-item">
                                <span>Mangoes (3 kg)</span>
                                <span>$23.97</span>
                            </div>
                            <div class="order-item">
                                <span>Apples (2 kg)</span>
                                <span>$7.98</span>
                            </div>
                        </div>
                        <div class="order-total">Total: $31.95</div>
                    </div>
                    
                    <div class="order-card">
                        <div class="order-header">
                            <div class="order-id">Order #ORD-003</div>
                            <div class="order-date">Oct 13, 2023</div>
                            <div class="order-status status-delivered">Delivered</div>
                        </div>
                        <div class="order-items">
                            <div class="order-item">
                                <span>Grapes (2 kg)</span>
                                <span>$11.98</span>
                            </div>
                            <div class="order-item">
                                <span>Bananas (1 kg)</span>
                                <span>$2.99</span>
                            </div>
                        </div>
                        <div class="order-total">Total: $14.97</div>
                    </div>
                </div>
                
                <!-- Checkout Form -->
                <div class="checkout-form">
                    <div class="management-header">
                        <h2>Place New Order</h2>
                    </div>
                    
                    <form id="orderForm">
                        <div class="form-row">
                            <div class="form-group">
                                <label for="customerName">Customer Name</label>
                                <input type="text" id="customerName" placeholder="Enter customer name" required>
                            </div>
                            <div class="form-group">
                                <label for="customerPhone">Phone Number</label>
                                <input type="tel" id="customerPhone" placeholder="Enter phone number" required>
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label for="deliveryAddress">Delivery Address</label>
                            <input type="text" id="deliveryAddress" placeholder="Enter delivery address" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="orderItems">Order Items</label>
                            <select id="orderItems" class="form-group input" multiple style="height: 120px;">
                                <option value="oranges" data-price="4.99">Fresh Oranges - $4.99/kg</option>
                                <option value="strawberries" data-price="6.99">Strawberries - $6.99/kg</option>
                                <option value="mangoes" data-price="7.99">Mangoes - $7.99/kg</option>
                                <option value="apples" data-price="3.99">Apples - $3.99/kg</option>
                                <option value="bananas" data-price="2.99">Bananas - $2.99/kg</option>
                                <option value="grapes" data-price="5.99">Grapes - $5.99/kg</option>
                            </select>
                            <small>Hold Ctrl to select multiple items</small>
                        </div>
                        
                        <div class="payment-options">
                            <div class="payment-option" data-method="cash">
                                <i class="fas fa-money-bill-wave"></i>
                                <div>Cash on Delivery</div>
                            </div>
                            <div class="payment-option" data-method="card">
                                <i class="fas fa-credit-card"></i>
                                <div>Credit Card</div>
                            </div>
                            <div class="payment-option" data-method="paypal">
                                <i class="fab fa-paypal"></i>
                                <div>PayPal</div>
                            </div>
                        </div>
                        
                        <button type="submit" class="btn checkout-btn" style="width: 100%;">Place Order</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <script>
        // DOM Elements
        const landingPage = document.getElementById('landingPage');
        const dashboardPage = document.getElementById('dashboardPage');
        const authModal = document.getElementById('authModal');
        const closeModal = document.getElementById('closeModal');
        const loginBtn = document.getElementById('loginBtn');
        const authTabs = document.querySelectorAll('.auth-tab');
        const loginForm = document.getElementById('loginForm');
        const registerForm = document.getElementById('registerForm');
        const switchToRegister = document.getElementById('switchToRegister');
        const switchToLogin = document.getElementById('switchToLogin');
        const logoutBtn = document.getElementById('logoutBtn');
        const userName = document.getElementById('userName');
        const userInitial = document.getElementById('userInitial');
        const cartIcon = document.getElementById('cartIcon');
        const addToCartButtons = document.querySelectorAll('.add-to-cart');
        const cartDisabledElements = document.querySelectorAll('.cart-disabled');
        const addFruitBtn = document.getElementById('addFruitBtn');
        const checkoutBtn = document.getElementById('checkoutBtn');
        const refreshOrdersBtn = document.getElementById('refreshOrdersBtn');
        const orderForm = document.getElementById('orderForm');
        const paymentOptions = document.querySelectorAll('.payment-option');
        
        // Header scroll effect
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 50) {
                header.classList.add('scrolled');
            } else {
                header.classList.remove('scrolled');
            }
        });

        // Show modal when clicking login button
        loginBtn.addEventListener('click', (e) => {
            e.preventDefault();
            authModal.classList.add('active');
            document.body.style.overflow = 'hidden';
        });
        
        // Close modal
        closeModal.addEventListener('click', () => {
            authModal.classList.remove('active');
            document.body.style.overflow = 'auto';
        });
        
        // Switch between login and register tabs
        authTabs.forEach(tab => {
            tab.addEventListener('click', () => {
                const tabName = tab.getAttribute('data-tab');
                
                // Update active tab
                authTabs.forEach(t => t.classList.remove('active'));
                tab.classList.add('active');
                
                // Show corresponding form
                if (tabName === 'login') {
                    loginForm.classList.add('active');
                    registerForm.classList.remove('active');
                } else {
                    loginForm.classList.remove('active');
                    registerForm.classList.add('active');
                }
            });
        });
        
        // Switch to register form from login footer
        switchToRegister.addEventListener('click', (e) => {
            e.preventDefault();
            authTabs.forEach(t => t.classList.remove('active'));
            document.querySelector('[data-tab="register"]').classList.add('active');
            loginForm.classList.remove('active');
            registerForm.classList.add('active');
        });
        
        // Switch to login form from register footer
        switchToLogin.addEventListener('click', (e) => {
            e.preventDefault();
            authTabs.forEach(t => t.classList.remove('active'));
            document.querySelector('[data-tab="login"]').classList.add('active');
            registerForm.classList.remove('active');
            loginForm.classList.add('active');
        });
        
        // Login form submission
        document.getElementById('loginFormData').addEventListener('submit', (e) => {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value;
            const name = email.split('@')[0]; // Extract name from email for demo
            
            // Store user info
            localStorage.setItem('userLoggedIn', 'true');
            localStorage.setItem('userName', name);
            localStorage.setItem('userEmail', email);
            
            // Update UI
            userName.textContent = name;
            userInitial.textContent = name.charAt(0).toUpperCase();
            
            // Enable cart functionality
            enableCartFunctionality();
            
            // Show dashboard
            landingPage.style.display = 'none';
            dashboardPage.style.display = 'block';
            authModal.classList.remove('active');
            document.body.style.overflow = 'auto';
            
            // Show success message with animation
            showNotification('Login successful! Welcome to your fruit management dashboard.', 'success');
        });
        
        // Registration form submission
        document.getElementById('registerFormData').addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('registerName').value;
            const email = document.getElementById('registerEmail').value;
            
            // Store user info
            localStorage.setItem('userLoggedIn', 'true');
            localStorage.setItem('userName', name);
            localStorage.setItem('userEmail', email);
            
            // Update UI
            userName.textContent = name;
            userInitial.textContent = name.charAt(0).toUpperCase();
            
            // Enable cart functionality
            enableCartFunctionality();
            
            // Show dashboard
            landingPage.style.display = 'none';
            dashboardPage.style.display = 'block';
            authModal.classList.remove('active');
            document.body.style.overflow = 'auto';
            
            // Show success message with animation
            showNotification('Registration successful! Welcome to your fruit management dashboard.', 'success');
        });
        
        // Logout functionality
        logoutBtn.addEventListener('click', (e) => {
            e.preventDefault();
            localStorage.removeItem('userLoggedIn');
            localStorage.removeItem('userName');
            localStorage.removeItem('userEmail');
            
            // Disable cart functionality
            disableCartFunctionality();
            
            // Show landing page
            landingPage.style.display = 'block';
            dashboardPage.style.display = 'none';
            
            // Show success message
            showNotification('You have been logged out successfully.', 'info');
        });
        
        // Enable cart functionality after login
        function enableCartFunctionality() {
            cartDisabledElements.forEach(element => {
                element.classList.remove('cart-disabled');
            });
            
            // Enable add to cart buttons
            addToCartButtons.forEach(button => {
                button.addEventListener('click', addToCart);
            });
            
            // Enable cart icon
            cartIcon.addEventListener('click', openCart);
            
            // Enable checkout button
            checkoutBtn.addEventListener('click', openCheckout);
        }
        
        // Disable cart functionality after logout
        function disableCartFunctionality() {
            cartDisabledElements.forEach(element => {
                element.classList.add('cart-disabled');
            });
            
            // Clear cart
            document.querySelector('.cart-items').innerHTML = '<p id="emptyCartMessage">Your cart is empty. Please login to add items.</p>';
            document.querySelector('.cart-total').textContent = 'Total: $0.00';
            document.querySelector('.cart-count').textContent = '0';
            
            // Remove event listeners from add to cart buttons
            addToCartButtons.forEach(button => {
                button.removeEventListener('click', addToCart);
            });
            
            // Remove event listener from cart icon
            cartIcon.removeEventListener('click', openCart);
            
            // Remove event listener from checkout button
            checkoutBtn.removeEventListener('click', openCheckout);
        }
        
        // Add to cart functionality
        function addToCart() {
            const productCard = this.closest('.product-card');
            const productTitle = productCard.querySelector('.product-title').textContent;
            const productPrice = productCard.querySelector('.product-price').textContent;
            const productImg = productCard.querySelector('.product-img').style.backgroundImage;
            const quantity = productCard.querySelector('.quantity span').textContent;
            
            // Remove empty cart message if it exists
            const emptyCartMessage = document.getElementById('emptyCartMessage');
            if (emptyCartMessage) {
                emptyCartMessage.remove();
            }
            
            // Create cart item
            const cartItem = document.createElement('div');
            cartItem.className = 'cart-item';
            cartItem.innerHTML = `
                <div class="cart-item-img" style="${productImg}"></div>
                <div class="cart-item-details">
                    <h3 class="cart-item-title">${productTitle}</h3>
                    <div class="cart-item-price">${productPrice}</div>
                    <div class="cart-item-actions">
                        <div class="quantity">
                            <button class="minus">-</button>
                            <span>${quantity}</span>
                            <button class="plus">+</button>
                        </div>
                        <button class="remove-item">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                </div>
            `;
            
            // Add to cart
            document.querySelector('.cart-items').appendChild(cartItem);
            
            // Update cart count
            const cartCount = document.querySelector('.cart-count');
            cartCount.textContent = parseInt(cartCount.textContent) + 1;
            
            // Update cart total
            updateCartTotal();
            
            // Add event listeners to new cart item
            const minusBtn = cartItem.querySelector('.minus');
            const plusBtn = cartItem.querySelector('.plus');
            const removeBtn = cartItem.querySelector('.remove-item');
            
            minusBtn.addEventListener('click', () => {
                const quantityElement = minusBtn.parentElement.querySelector('span');
                let quantity = parseInt(quantityElement.textContent);
                if (quantity > 1) {
                    quantityElement.textContent = quantity - 1;
                    updateCartTotal();
                }
            });
            
            plusBtn.addEventListener('click', () => {
                const quantityElement = plusBtn.parentElement.querySelector('span');
                let quantity = parseInt(quantityElement.textContent);
                quantityElement.textContent = quantity + 1;
                updateCartTotal();
            });
            
            removeBtn.addEventListener('click', () => {
                cartItem.style.animation = 'slideInRight 0.5s ease reverse';
                setTimeout(() => {
                    cartItem.remove();
                    updateCartTotal();
                    
                    // Update cart count
                    const cartCount = document.querySelector('.cart-count');
                    cartCount.textContent = parseInt(cartCount.textContent) - 1;
                    
                    // Show empty message if cart is empty
                    if (document.querySelector('.cart-items').children.length === 0) {
                        document.querySelector('.cart-items').innerHTML = '<p id="emptyCartMessage">Your cart is empty</p>';
                    }
                }, 500);
            });
            
            // Show success message
            showNotification(`${productTitle} added to cart!`, 'success');
        }
        
        // Open cart sidebar
        function openCart() {
            document.getElementById('cartSidebar').classList.add('active');
        }
        
        // Close cart sidebar
        document.getElementById('closeCart').addEventListener('click', () => {
            document.getElementById('cartSidebar').classList.remove('active');
        });
        
        // Update cart total
        function updateCartTotal() {
            // In a real application, you would calculate the total based on all items
            // For this demo, we'll just update the displayed total
            const cartItems = document.querySelectorAll('.cart-item');
            let total = 0;
            
            cartItems.forEach(item => {
                const priceText = item.querySelector('.cart-item-price').textContent;
                const price = parseFloat(priceText.replace('$', '').replace('/kg', ''));
                const quantity = parseInt(item.querySelector('.quantity span').textContent);
                total += price * quantity;
            });
            
            document.querySelector('.cart-total').textContent = `Total: $${total.toFixed(2)}`;
        }
        
        // Check if user is already logged in
        if (localStorage.getItem('userLoggedIn') === 'true') {
            const name = localStorage.getItem('userName') || 'User';
            const email = localStorage.getItem('userEmail') || 'user@example.com';
            
            // Update UI
            userName.textContent = name;
            userInitial.textContent = name.charAt(0).toUpperCase();
            
            // Enable cart functionality
            enableCartFunctionality();
            
            // Show dashboard
            landingPage.style.display = 'none';
            dashboardPage.style.display = 'block';
        }
        
        // Shop Now and Weekly Deals buttons - show login modal
        document.getElementById('shopNowBtn').addEventListener('click', (e) => {
            e.preventDefault();
            authModal.classList.add('active');
            document.body.style.overflow = 'hidden';
        });
        
        document.getElementById('weeklyDealsBtn').addEventListener('click', (e) => {
            e.preventDefault();
            authModal.classList.add('active');
            document.body.style.overflow = 'hidden';
        });
        
        // Quantity buttons functionality (for product cards)
        const plusButtons = document.querySelectorAll('.plus');
        const minusButtons = document.querySelectorAll('.minus');
        
        plusButtons.forEach(button => {
            button.addEventListener('click', () => {
                const quantityElement = button.parentElement.querySelector('span');
                let quantity = parseInt(quantityElement.textContent);
                quantityElement.textContent = quantity + 1;
            });
        });
        
        minusButtons.forEach(button => {
            button.addEventListener('click', () => {
                const quantityElement = button.parentElement.querySelector('span');
                let quantity = parseInt(quantityElement.textContent);
                if (quantity > 1) {
                    quantityElement.textContent = quantity - 1;
                }
            });
        });
        
        // Add Fruit Button
        addFruitBtn.addEventListener('click', () => {
            showNotification('Add Fruit functionality would open a form in a real application.', 'info');
        });
        
        // Edit and Delete buttons in fruit table
        document.querySelectorAll('.action-btn.edit').forEach(button => {
            button.addEventListener('click', () => {
                const fruitName = button.closest('tr').querySelector('td:first-child').textContent;
                showNotification(`Edit functionality for ${fruitName} would open a form in a real application.`, 'info');
            });
        });
        
        document.querySelectorAll('.action-btn.delete').forEach(button => {
            button.addEventListener('click', () => {
                const fruitName = button.closest('tr').querySelector('td:first-child').textContent;
                if (confirm(`Are you sure you want to delete ${fruitName} from inventory?`)) {
                    showNotification(`${fruitName} has been deleted from inventory.`, 'success');
                    // In a real application, you would remove the row from the table
                }
            });
        });
        
        // Refresh Orders Button
        refreshOrdersBtn.addEventListener('click', () => {
            showNotification('Orders refreshed successfully!', 'success');
        });
        
        // Payment Options Selection
        paymentOptions.forEach(option => {
            option.addEventListener('click', () => {
                paymentOptions.forEach(opt => opt.classList.remove('selected'));
                option.classList.add('selected');
            });
        });
        
        // Order Form Submission
        orderForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const customerName = document.getElementById('customerName').value;
            const customerPhone = document.getElementById('customerPhone').value;
            const deliveryAddress = document.getElementById('deliveryAddress').value;
            const selectedItems = Array.from(document.getElementById('orderItems').selectedOptions);
            const selectedPayment = document.querySelector('.payment-option.selected');
            
            if (!customerName || !customerPhone || !deliveryAddress) {
                showNotification('Please fill in all customer details.', 'error');
                return;
            }
            
            if (selectedItems.length === 0) {
                showNotification('Please select at least one fruit item.', 'error');
                return;
            }
            
            if (!selectedPayment) {
                showNotification('Please select a payment method.', 'error');
                return;
            }
            
            const orderId = 'ORD-' + Math.floor(1000 + Math.random() * 9000);
            const paymentMethod = selectedPayment.getAttribute('data-method');
            
            // Calculate total
            let total = 0;
            selectedItems.forEach(item => {
                const price = parseFloat(item.getAttribute('data-price'));
                total += price;
            });
            
            // Show success message
            showNotification(`Order #${orderId} placed successfully for ${customerName}! Total: $${total.toFixed(2)}`, 'success');
            
            // Reset form
            orderForm.reset();
            paymentOptions.forEach(opt => opt.classList.remove('selected'));
        });
        
        // Open Checkout
        function openCheckout() {
            document.getElementById('cartSidebar').classList.remove('active');
            // Scroll to checkout form
            document.querySelector('.checkout-form').scrollIntoView({ behavior: 'smooth' });
        }
        
        // Show notification function
        function showNotification(message, type) {
            // Create notification element
            const notification = document.createElement('div');
            notification.className = `notification ${type}`;
            notification.innerHTML = `
                <div class="notification-content">
                    <i class="fas fa-${type === 'success' ? 'check-circle' : type === 'error' ? 'exclamation-circle' : 'info-circle'}"></i>
                    <span>${message}</span>
                </div>
            `;
            
            // Add styles for notification
            const style = document.createElement('style');
            style.textContent = `
                .notification {
                    position: fixed;
                    top: 20px;
                    right: 20px;
                    background: white;
                    padding: 15px 25px;
                    border-radius: 10px;
                    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
                    z-index: 4000;
                    transform: translateX(150%);
                    transition: transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
                    border-left: 4px solid ${type === 'success' ? 'var(--primary)' : type === 'error' ? '#f44336' : 'var(--secondary)'};
                }
                .notification.success {
                    border-left-color: var(--primary);
                }
                .notification.error {
                    border-left-color: #f44336;
                }
                .notification.info {
                    border-left-color: var(--secondary);
                }
                .notification-content {
                    display: flex;
                    align-items: center;
                    gap: 10px;
                }
                .notification-content i {
                    font-size: 20px;
                    color: ${type === 'success' ? 'var(--primary)' : type === 'error' ? '#f44336' : 'var(--secondary)'};
                }
            `;
            document.head.appendChild(style);
            
            // Add to body
            document.body.appendChild(notification);
            
            // Animate in
            setTimeout(() => {
                notification.style.transform = 'translateX(0)';
            }, 100);
            
            // Remove after 3 seconds
            setTimeout(() => {
                notification.style.transform = 'translateX(150%)';
                setTimeout(() => {
                    notification.remove();
                    style.remove();
                }, 500);
            }, 3000);
        }
        
        // Add animation to elements when they come into view
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.animationPlayState = 'running';
                    observer.unobserve(entry.target);
                }
            });
        }, observerOptions);
        
        // Observe all product and category cards
        document.querySelectorAll('.product-card, .category-card, .dashboard-card, .fruit-management, .customer-orders, .checkout-form').forEach(card => {
            if (card.style.animationPlayState) {
                card.style.animationPlayState = 'paused';
                observer.observe(card);
            }
        });
    </script>
</body>
</html>
