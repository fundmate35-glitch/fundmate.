<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fundmate - Smart Fundraising Platform</title>
    <style>
        body {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: #f9fafb;
            color: #111827;
        }

        * {
            box-sizing: border-box;
        }

        /* Navigation Styles */
        .navbar {
            background: white;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 50;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 64px;
        }

        .logo {
            display: flex;
            align-items: center;
        }

        .logo-icon {
            width: 32px;
            height: 32px;
            background: linear-gradient(135deg, #8b5cf6, #3b82f6);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 18px;
        }

        .logo-text {
            margin-left: 8px;
            font-size: 20px;
            font-weight: bold;
        }

        .nav-menu {
            display: flex;
            gap: 16px;
        }

        .nav-btn {
            padding: 8px 12px;
            border: none;
            background: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 500;
            transition: all 0.2s;
        }

        .nav-btn.active {
            background: #f3f4f6;
            color: #8b5cf6;
        }

        .nav-btn:hover {
            background: #f3f4f6;
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .btn-primary {
            background: linear-gradient(135deg, #8b5cf6, #3b82f6);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(139, 92, 246, 0.3);
        }

        .btn-primary::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }

        .btn-primary:hover::before {
            left: 100%;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(139, 92, 246, 0.4);
        }

        .btn-primary:active {
            transform: translateY(0);
        }

        .user-avatar {
            width: 32px;
            height: 32px;
            background: #d1d5db;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #6b7280;
            font-weight: 500;
        }

        /* Main Content */
        .main-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 32px 20px;
        }

        .section {
            display: none;
        }

        .section.active {
            display: block;
        }

        /* Welcome Header */
        .welcome-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 12px;
            padding: 32px;
            color: white;
            margin-bottom: 32px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .welcome-text h1 {
            font-size: 28px;
            font-weight: bold;
            margin: 0 0 8px 0;
        }

        .welcome-text p {
            margin: 0;
            opacity: 0.9;
        }

        .welcome-stats {
            text-align: right;
        }

        .welcome-stats .amount {
            font-size: 24px;
            font-weight: bold;
            margin: 0;
        }

        .welcome-stats .label {
            opacity: 0.8;
            font-size: 14px;
            margin: 4px 0 0 0;
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 24px;
            margin-bottom: 32px;
        }

        .stat-card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid rgba(255,255,255,0.2);
            position: relative;
            overflow: hidden;
        }

        .stat-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #8b5cf6, #3b82f6, #10b981);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .stat-card:hover::before {
            transform: scaleX(1);
        }

        .stat-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }

        .stat-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 16px;
        }

        .stat-info h3 {
            color: #6b7280;
            font-size: 14px;
            font-weight: 500;
            margin: 0 0 4px 0;
        }

        .stat-info .value {
            font-size: 24px;
            font-weight: bold;
            margin: 0;
        }

        .stat-icon {
            width: 48px;
            height: 48px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
        }

        .stat-change {
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .stat-change .positive {
            color: #10b981;
            font-weight: 500;
        }

        .stat-change .neutral {
            color: #6b7280;
        }

        /* Content Grid */
        .content-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 32px;
        }

        /* Campaign List */
        .campaign-list {
            background: white;
            border-radius: 12px;
            padding: 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
        }

        .section-header h3 {
            font-size: 18px;
            font-weight: 600;
            margin: 0;
        }

        .link-btn {
            color: #8b5cf6;
            text-decoration: none;
            font-weight: 500;
            font-size: 14px;
        }

        .link-btn:hover {
            color: #7c3aed;
        }

        .campaign-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px;
            background: #f9fafb;
            border-radius: 8px;
            margin-bottom: 16px;
        }

        .campaign-info {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .campaign-avatar {
            width: 48px;
            height: 48px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 16px;
        }

        .campaign-details h4 {
            font-weight: 600;
            margin: 0 0 4px 0;
        }

        .campaign-details p {
            color: #6b7280;
            font-size: 14px;
            margin: 0;
        }

        .campaign-stats {
            text-align: right;
        }

        .campaign-amount {
            font-weight: 600;
            margin: 0 0 4px 0;
        }

        .campaign-goal {
            color: #6b7280;
            font-size: 14px;
            margin: 0 0 8px 0;
        }

        .progress-bar {
            width: 96px;
            height: 8px;
            background: #e5e7eb;
            border-radius: 4px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            border-radius: 4px;
            transition: width 0.8s ease;
        }

        /* Quick Actions */
        .quick-actions {
            background: white;
            border-radius: 12px;
            padding: 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }

        .action-btn {
            width: 100%;
            padding: 16px;
            border: none;
            border-radius: 8px;
            text-align: left;
            cursor: pointer;
            margin-bottom: 16px;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .action-btn.primary {
            background: #8b5cf6;
            color: white;
        }

        .action-btn.primary:hover {
            background: #7c3aed;
        }

        .action-btn.secondary {
            background: #f3f4f6;
            color: #374151;
        }

        .action-btn.secondary:hover {
            background: #e5e7eb;
        }

        .action-btn.blue {
            background: #dbeafe;
            color: #1d4ed8;
        }

        .action-btn.blue:hover {
            background: #bfdbfe;
        }

        .action-icon {
            font-size: 20px;
        }

        .action-text .title {
            font-weight: 600;
            margin: 0 0 4px 0;
        }

        .action-text .subtitle {
            font-size: 14px;
            opacity: 0.8;
            margin: 0;
        }

        /* Campaign Cards */
        .campaign-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }

        .campaign-card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .campaign-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .campaign-image {
            height: 192px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 32px;
            font-weight: bold;
        }

        .campaign-content {
            padding: 24px;
        }

        .campaign-content h3 {
            font-weight: 600;
            margin: 0 0 8px 0;
        }

        .campaign-content p {
            color: #6b7280;
            font-size: 14px;
            margin: 0 0 16px 0;
            line-height: 1.5;
        }

        .campaign-progress {
            margin-bottom: 16px;
        }

        .progress-header {
            display: flex;
            justify-content: space-between;
            font-size: 14px;
            margin-bottom: 8px;
        }

        .progress-header .label {
            color: #6b7280;
        }

        .progress-header .amount {
            font-weight: 600;
        }

        .campaign-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .donor-count {
            color: #6b7280;
            font-size: 14px;
        }

        .manage-btn {
            color: #8b5cf6;
            text-decoration: none;
            font-weight: 500;
            font-size: 14px;
        }

        .manage-btn:hover {
            color: #7c3aed;
        }

        /* Payment Methods */
        .payment-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 32px;
            margin-bottom: 32px;
        }

        .payment-card {
            background: white;
            border-radius: 12px;
            padding: 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }

        .payment-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
        }

        .payment-info {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .payment-icon {
            width: 48px;
            height: 48px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
        }

        .payment-details h3 {
            font-size: 18px;
            font-weight: 600;
            margin: 0 0 4px 0;
        }

        .payment-details p {
            color: #6b7280;
            font-size: 14px;
            margin: 0;
        }

        .status-badge {
            background: #dcfce7;
            color: #166534;
            padding: 4px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: 500;
        }

        .qr-container {
            text-align: center;
            margin-bottom: 16px;
        }

        .qr-code {
            width: 150px;
            height: 150px;
            background: #f3f4f6;
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            margin: 0 auto 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #6b7280;
        }

        .qr-text {
            color: #6b7280;
            font-size: 14px;
            margin: 0;
        }

        .address-container {
            background: #f9fafb;
            border-radius: 8px;
            padding: 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .address-info {
            flex: 1;
            margin-right: 12px;
        }

        .address-label {
            color: #6b7280;
            font-size: 12px;
            margin: 0 0 4px 0;
        }

        .address-value {
            font-family: monospace;
            font-size: 14px;
            word-break: break-all;
            margin: 0;
        }

        .copy-btn {
            background: #8b5cf6;
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 8px;
            font-weight: 500;
            cursor: pointer;
            transition: background 0.2s;
        }

        .copy-btn:hover {
            background: #7c3aed;
        }

        /* Traditional Payment Methods */
        .traditional-payments {
            background: white;
            border-radius: 12px;
            padding: 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            margin-bottom: 32px;
        }

        .payment-methods {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 24px;
        }

        .payment-method {
            border: 1px solid #e5e7eb;
            border-radius: 8px;
            padding: 16px;
            text-align: center;
        }

        .method-icon {
            width: 48px;
            height: 48px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 12px;
            font-size: 20px;
        }

        .method-title {
            font-weight: 600;
            margin: 0 0 8px 0;
        }

        .method-description {
            color: #6b7280;
            font-size: 14px;
            margin: 0 0 8px 0;
        }

        /* Telegram Support */
        .telegram-support {
            background: linear-gradient(135deg, #3b82f6, #1d4ed8);
            border-radius: 12px;
            padding: 24px;
            color: white;
        }

        .telegram-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 24px;
        }

        .telegram-info h3 {
            font-size: 20px;
            font-weight: 600;
            margin: 0 0 8px 0;
        }

        .telegram-info p {
            opacity: 0.9;
            margin: 0;
        }

        .telegram-actions {
            display: flex;
            align-items: center;
            gap: 24px;
        }

        .telegram-qr {
            text-align: center;
        }

        .telegram-qr-code {
            width: 120px;
            height: 120px;
            background: rgba(255,255,255,0.2);
            border: 1px solid rgba(255,255,255,0.3);
            border-radius: 8px;
            margin: 0 auto 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .telegram-qr-text {
            font-size: 14px;
            opacity: 0.9;
            margin: 0;
        }

        .telegram-btn {
            background: white;
            color: #1d4ed8;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            font-weight: 500;
            cursor: pointer;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: background 0.2s;
        }

        .telegram-btn:hover {
            background: #f8fafc;
        }

        /* Modal */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 100;
            padding: 16px;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: white;
            border-radius: 12px;
            max-width: 600px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-header {
            padding: 24px;
            border-bottom: 1px solid #e5e7eb;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .modal-title {
            font-size: 20px;
            font-weight: 600;
            margin: 0;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 24px;
            color: #6b7280;
            cursor: pointer;
            padding: 0;
            width: 32px;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .close-btn:hover {
            color: #374151;
        }

        .modal-body {
            padding: 24px;
        }

        .form-group {
            margin-bottom: 24px;
        }

        .form-label {
            display: block;
            font-weight: 500;
            margin-bottom: 8px;
            color: #374151;
        }

        .form-input {
            width: 100%;
            padding: 12px 16px;
            border: 1px solid #d1d5db;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.2s;
        }

        .form-input:focus {
            outline: none;
            border-color: #8b5cf6;
            box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.1);
        }

        .form-textarea {
            resize: vertical;
            min-height: 100px;
        }

        .form-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
        }

        .modal-footer {
            padding: 24px;
            border-top: 1px solid #e5e7eb;
            display: flex;
            justify-content: flex-end;
            gap: 12px;
        }

        .btn-secondary {
            background: white;
            color: #374151;
            border: 1px solid #d1d5db;
            padding: 12px 24px;
            border-radius: 8px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn-secondary:hover {
            background: #f9fafb;
        }

        /* Notification */
        .notification {
            position: fixed;
            top: 16px;
            right: 16px;
            background: #10b981;
            color: white;
            padding: 16px 24px;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            display: none;
            align-items: center;
            gap: 8px;
            z-index: 200;
            animation: slideIn 0.3s ease;
        }

        .notification.active {
            display: flex;
        }

        @keyframes slideIn {
            from {
                transform: translateX(100%);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-menu {
                display: none;
            }

            .welcome-header {
                flex-direction: column;
                text-align: center;
                gap: 16px;
            }

            .welcome-stats {
                text-align: center;
            }

            .content-grid {
                grid-template-columns: 1fr;
            }

            .payment-grid {
                grid-template-columns: 1fr;
            }

            .form-grid {
                grid-template-columns: 1fr;
            }

            .telegram-content {
                flex-direction: column;
                text-align: center;
            }
        }

        /* Enhanced Animations & Transitions */
        .pulse {
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% {
                opacity: 1;
            }
            50% {
                opacity: 0.7;
            }
        }

        .fade-in {
            animation: fadeIn 0.6s ease-out;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .scale-in {
            animation: scaleIn 0.3s ease-out;
        }

        @keyframes scaleIn {
            from {
                opacity: 0;
                transform: scale(0.9);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .bounce-in {
            animation: bounceIn 0.6s ease-out;
        }

        @keyframes bounceIn {
            0% {
                opacity: 0;
                transform: scale(0.3);
            }
            50% {
                opacity: 1;
                transform: scale(1.05);
            }
            70% {
                transform: scale(0.9);
            }
            100% {
                opacity: 1;
                transform: scale(1);
            }
        }

        .slide-up {
            animation: slideUp 0.4s ease-out;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Hover Effects */
        .hover-lift {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .hover-lift:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
        }

        .hover-glow {
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .hover-glow::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }

        .hover-glow:hover::before {
            left: 100%;
        }

        /* Glass Morphism Effects */
        .glass {
            background: rgba(255, 255, 255, 0.25);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.18);
        }

        .glass-dark {
            background: rgba(0, 0, 0, 0.25);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.18);
        }

        /* Gradient Backgrounds */
        .gradient-purple {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .gradient-blue {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .gradient-green {
            background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
        }

        .gradient-orange {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
        }

        /* Loading States */
        .loading {
            position: relative;
            overflow: hidden;
        }

        .loading::after {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            animation: loading 1.5s infinite;
        }

        @keyframes loading {
            0% {
                left: -100%;
            }
            100% {
                left: 100%;
            }
        }

        /* Interactive Elements */
        .interactive {
            cursor: pointer;
            transition: all 0.2s ease;
            user-select: none;
        }

        .interactive:active {
            transform: scale(0.98);
        }

        /* Tooltip */
        .tooltip {
            position: relative;
            display: inline-block;
        }

        .tooltip .tooltiptext {
            visibility: hidden;
            width: 120px;
            background-color: #333;
            color: #fff;
            text-align: center;
            border-radius: 6px;
            padding: 8px;
            position: absolute;
            z-index: 1;
            bottom: 125%;
            left: 50%;
            margin-left: -60px;
            opacity: 0;
            transition: opacity 0.3s;
            font-size: 12px;
        }

        .tooltip .tooltiptext::after {
            content: "";
            position: absolute;
            top: 100%;
            left: 50%;
            margin-left: -5px;
            border-width: 5px;
            border-style: solid;
            border-color: #333 transparent transparent transparent;
        }

        .tooltip:hover .tooltiptext {
            visibility: visible;
            opacity: 1;
        }

        /* Enhanced Progress Bars */
        .progress-bar {
            position: relative;
            overflow: hidden;
        }

        .progress-bar::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            bottom: 0;
            right: 0;
            background-image: linear-gradient(
                -45deg,
                rgba(255, 255, 255, .2) 25%,
                transparent 25%,
                transparent 50%,
                rgba(255, 255, 255, .2) 50%,
                rgba(255, 255, 255, .2) 75%,
                transparent 75%,
                transparent
            );
            background-size: 50px 50px;
            animation: move 2s linear infinite;
        }

        @keyframes move {
            0% {
                background-position: 0 0;
            }
            100% {
                background-position: 50px 50px;
            }
        }

        /* Micro Interactions */
        .micro-bounce {
            animation: microBounce 0.6s ease-in-out;
        }

        @keyframes microBounce {
            0%, 20%, 53%, 80%, 100% {
                transform: translate3d(0,0,0);
            }
            40%, 43% {
                transform: translate3d(0, -8px, 0);
            }
            70% {
                transform: translate3d(0, -4px, 0);
            }
            90% {
                transform: translate3d(0, -2px, 0);
            }
        }

        /* Enhanced Shadows */
        .shadow-soft {
            box-shadow: 0 2px 15px rgba(0,0,0,0.08);
        }

        .shadow-medium {
            box-shadow: 0 4px 20px rgba(0,0,0,0.12);
        }

        .shadow-strong {
            box-shadow: 0 8px 30px rgba(0,0,0,0.16);
        }

        /* Floating Action Button */
        .fab {
            position: fixed;
            bottom: 24px;
            right: 24px;
            width: 56px;
            height: 56px;
            border-radius: 50%;
            background: linear-gradient(135deg, #8b5cf6, #3b82f6);
            color: white;
            border: none;
            font-size: 24px;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(139, 92, 246, 0.4);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            z-index: 1000;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .fab:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 25px rgba(139, 92, 246, 0.6);
        }

        .fab:active {
            transform: scale(0.95);
        }

        /* Enhanced Cards */
        .enhanced-card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid rgba(255,255,255,0.2);
            position: relative;
            overflow: hidden;
        }

        .enhanced-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 2px;
            background: linear-gradient(90deg, #8b5cf6, #3b82f6, #10b981);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .enhanced-card:hover::before {
            transform: scaleX(1);
        }

        .enhanced-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }

        /* Status Indicators */
        .status-indicator {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 500;
        }

        .status-active {
            background: #dcfce7;
            color: #166534;
        }

        .status-pending {
            background: #fef3c7;
            color: #92400e;
        }

        .status-completed {
            background: #dbeafe;
            color: #1e40af;
        }

        /* Enhanced Buttons */
        .btn-enhanced {
            position: relative;
            overflow: hidden;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .btn-enhanced::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }

        .btn-enhanced:hover::before {
            left: 100%;
        }

        /* Ripple Effect */
        .ripple {
            position: relative;
            overflow: hidden;
        }

        .ripple::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255,255,255,0.5);
            transform: translate(-50%, -50%);
            transition: width 0.6s, height 0.6s;
        }

        .ripple:active::after {
            width: 300px;
            height: 300px;
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">
                <div class="logo-icon">F</div>
                <span class="logo-text">Fundmate</span>
            </div>
            <div class="nav-menu">
                <button class="nav-btn active" onclick="showSection('dashboard')">Dashboard</button>
                <button class="nav-btn" onclick="showSection('campaigns')">Campaigns</button>
                <button class="nav-btn" onclick="showSection('analytics')">Analytics</button>
                <button class="nav-btn" onclick="showSection('payments')">Payments</button>
            </div>
            <div class="nav-actions">
                <button class="btn-primary" onclick="showCreateCampaign()">Create Campaign</button>
                <div class="user-avatar">U</div>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="main-container">
        
        <!-- Dashboard Section -->
        <div id="dashboard" class="section active">
            <!-- Welcome Header -->
            <div class="welcome-header">
                <div class="welcome-text">
                    <h1>Welcome back, User! 👋</h1>
                    <p>Your fundraising campaigns are performing great this month.</p>
                </div>
                <div class="welcome-stats">
                    <div class="amount" id="totalRaised">$24,580</div>
                    <div class="label">Total Raised This Month</div>
                </div>
            </div>

            <!-- Stats Cards -->
            <div class="stats-grid">
                <div class="stat-card fade-in hover-lift interactive" style="animation-delay: 0.1s;">
                    <div class="stat-header">
                        <div class="stat-info">
                            <h3>Active Campaigns</h3>
                            <p class="value pulse">8</p>
                        </div>
                        <div class="stat-icon" style="background: linear-gradient(135deg, #dcfce7, #bbf7d0); color: #16a34a; box-shadow: 0 4px 15px rgba(22, 163, 74, 0.2);">📊</div>
                    </div>
                    <div class="stat-change">
                        <span class="positive">+12%</span>
                        <span class="neutral">from last month</span>
                    </div>
                </div>

                <div class="stat-card fade-in hover-lift interactive" style="animation-delay: 0.2s;">
                    <div class="stat-header">
                        <div class="stat-info">
                            <h3>Total Donors</h3>
                            <p class="value pulse" id="totalDonors">1,247</p>
                        </div>
                        <div class="stat-icon" style="background: linear-gradient(135deg, #dbeafe, #bfdbfe); color: #2563eb; box-shadow: 0 4px 15px rgba(37, 99, 235, 0.2);">👥</div>
                    </div>
                    <div class="stat-change">
                        <span class="positive">+8%</span>
                        <span class="neutral">from last month</span>
                    </div>
                </div>

                <div class="stat-card fade-in hover-lift interactive" style="animation-delay: 0.3s;">
                    <div class="stat-header">
                        <div class="stat-info">
                            <h3>Success Rate</h3>
                            <p class="value pulse">94%</p>
                        </div>
                        <div class="stat-icon" style="background: linear-gradient(135deg, #f3e8ff, #e9d5ff); color: #8b5cf6; box-shadow: 0 4px 15px rgba(139, 92, 246, 0.2);">🎯</div>
                    </div>
                    <div class="stat-change">
                        <span class="positive">+3%</span>
                        <span class="neutral">from last month</span>
                    </div>
                </div>

                <div class="stat-card fade-in hover-lift interactive" style="animation-delay: 0.4s;">
                    <div class="stat-header">
                        <div class="stat-info">
                            <h3>Avg. Donation</h3>
                            <p class="value pulse">$127</p>
                        </div>
                        <div class="stat-icon" style="background: linear-gradient(135deg, #fef3c7, #fde68a); color: #d97706; box-shadow: 0 4px 15px rgba(217, 119, 6, 0.2);">💰</div>
                    </div>
                    <div class="stat-change">
                        <span class="positive">+15%</span>
                        <span class="neutral">from last month</span>
                    </div>
                </div>
            </div>

            <!-- Recent Activity & Quick Actions -->
            <div class="content-grid">
                <!-- Recent Campaigns -->
                <div class="campaign-list">
                    <div class="section-header">
                        <h3>Recent Campaigns</h3>
                        <a href="#" class="link-btn">View All</a>
                    </div>
                    <div class="campaign-item hover-lift interactive slide-up" style="animation-delay: 0.1s;">
                        <div class="campaign-info">
                            <div class="campaign-avatar hover-glow" style="background: linear-gradient(135deg, #10b981, #3b82f6); box-shadow: 0 4px 15px rgba(16, 185, 129, 0.3);">EC</div>
                            <div class="campaign-details">
                                <h4>Emergency Care Fund</h4>
                                <p>Healthcare • Created 2 days ago</p>
                            </div>
                        </div>
                        <div class="campaign-stats">
                            <div class="campaign-amount pulse" id="ec-amount">$8,450</div>
                            <div class="campaign-goal">of $15,000</div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="background: linear-gradient(90deg, #10b981, #34d399); width: 56%; box-shadow: 0 2px 10px rgba(16, 185, 129, 0.3);" id="ec-progress"></div>
                            </div>
                        </div>
                    </div>

                    <div class="campaign-item hover-lift interactive slide-up" style="animation-delay: 0.2s;">
                        <div class="campaign-info">
                            <div class="campaign-avatar hover-glow" style="background: linear-gradient(135deg, #8b5cf6, #ec4899); box-shadow: 0 4px 15px rgba(139, 92, 246, 0.3);">ED</div>
                            <div class="campaign-details">
                                <h4>Education Support</h4>
                                <p>Education • Created 5 days ago</p>
                            </div>
                        </div>
                        <div class="campaign-stats">
                            <div class="campaign-amount pulse" id="ed-amount">$12,300</div>
                            <div class="campaign-goal">of $20,000</div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="background: linear-gradient(90deg, #8b5cf6, #a78bfa); width: 61%; box-shadow: 0 2px 10px rgba(139, 92, 246, 0.3);" id="ed-progress"></div>
                            </div>
                        </div>
                    </div>

                    <div class="campaign-item hover-lift interactive slide-up" style="animation-delay: 0.3s;">
                        <div class="campaign-info">
                            <div class="campaign-avatar hover-glow" style="background: linear-gradient(135deg, #f59e0b, #f97316); box-shadow: 0 4px 15px rgba(245, 158, 11, 0.3);">CR</div>
                            <div class="campaign-details">
                                <h4>Community Relief</h4>
                                <p>Community • Created 1 week ago</p>
                            </div>
                        </div>
                        <div class="campaign-stats">
                            <div class="campaign-amount micro-bounce" style="color: #10b981;">$25,000 ✓</div>
                            <div class="campaign-goal">of $25,000</div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="background: linear-gradient(90deg, #10b981, #34d399); width: 100%; box-shadow: 0 2px 10px rgba(16, 185, 129, 0.4);"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Quick Actions -->
                <div class="quick-actions">
                    <h3>Quick Actions</h3>
                    <button class="action-btn primary" onclick="showCreateCampaign()">
                        <span class="action-icon">🚀</span>
                        <div class="action-text">
                            <div class="title">Create Campaign</div>
                            <div class="subtitle">Start a new fundraiser</div>
                        </div>
                    </button>

                    <button class="action-btn secondary" onclick="showSection('analytics')">
                        <span class="action-icon">📈</span>
                        <div class="action-text">
                            <div class="title">View Analytics</div>
                            <div class="subtitle">Track performance</div>
                        </div>
                    </button>

                    <button class="action-btn secondary" onclick="showSection('payments')">
                        <span class="action-icon">💳</span>
                        <div class="action-text">
                            <div class="title">Payment Methods</div>
                            <div class="subtitle">Manage payments</div>
                        </div>
                    </button>

                    <button class="action-btn blue" onclick="showTelegramSection()">
                        <span class="action-icon">📱</span>
                        <div class="action-text">
                            <div class="title">Telegram Support</div>
                            <div class="subtitle">Get help instantly</div>
                        </div>
                    </button>
                </div>
            </div>
        </div>

        <!-- Campaigns Section -->
        <div id="campaigns" class="section">
            <div class="section-header">
                <h2 style="font-size: 24px; font-weight: bold; margin: 0;">My Campaigns</h2>
                <button class="btn-primary" onclick="showCreateCampaign()">+ New Campaign</button>
            </div>

            <div class="campaign-grid">
                <!-- Campaign Card 1 -->
                <div class="campaign-card">
                    <div class="campaign-image" style="background: linear-gradient(135deg, #10b981, #3b82f6);">EC</div>
                    <div class="campaign-content">
                        <h3>Emergency Care Fund</h3>
                        <p>Supporting families in medical emergencies with immediate financial assistance.</p>
                        <div class="campaign-progress">
                            <div class="progress-header">
                                <span class="label">Progress</span>
                                <span class="amount">$8,450 / $15,000</span>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="background: #10b981; width: 56%;"></div>
                            </div>
                        </div>
                        <div class="campaign-footer">
                            <span class="donor-count">142 donors</span>
                            <a href="#" class="manage-btn">Manage</a>
                        </div>
                    </div>
                </div>

                <!-- Campaign Card 2 -->
                <div class="campaign-card">
                    <div class="campaign-image" style="background: linear-gradient(135deg, #8b5cf6, #ec4899);">ED</div>
                    <div class="campaign-content">
                        <h3>Education Support</h3>
                        <p>Providing scholarships and educational resources for underprivileged students.</p>
                        <div class="campaign-progress">
                            <div class="progress-header">
                                <span class="label">Progress</span>
                                <span class="amount">$12,300 / $20,000</span>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="background: #8b5cf6; width: 61%;"></div>
                            </div>
                        </div>
                        <div class="campaign-footer">
                            <span class="donor-count">89 donors</span>
                            <a href="#" class="manage-btn">Manage</a>
                        </div>
                    </div>
                </div>

                <!-- Campaign Card 3 -->
                <div class="campaign-card">
                    <div class="campaign-image" style="background: linear-gradient(135deg, #f59e0b, #f97316);">CR</div>
                    <div class="campaign-content">
                        <h3>Community Relief</h3>
                        <p>Disaster relief fund for communities affected by natural disasters.</p>
                        <div class="campaign-progress">
                            <div class="progress-header">
                                <span class="label">Progress</span>
                                <span class="amount" style="color: #10b981;">$25,000 / $25,000 ✓</span>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="background: #10b981; width: 100%;"></div>
                            </div>
                        </div>
                        <div class="campaign-footer">
                            <span class="donor-count">203 donors</span>
                            <span style="color: #10b981; font-weight: 500; font-size: 14px;">Completed</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Analytics Section -->
        <div id="analytics" class="section">
            <h2 style="font-size: 24px; font-weight: bold; margin: 0 0 32px 0;">Analytics Dashboard</h2>
            
            <div class="stats-grid">
                <div class="stat-card">
                    <h3 style="margin: 0 0 16px 0;">Monthly Donations</h3>
                    <div style="height: 200px; background: #f9fafb; border-radius: 8px; display: flex; align-items: center; justify-content: center; color: #6b7280;">
                        📊 Chart: $24,580 this month
                    </div>
                </div>

                <div class="stat-card">
                    <h3 style="margin: 0 0 16px 0;">Campaign Performance</h3>
                    <div style="height: 200px; background: #f9fafb; border-radius: 8px; display: flex; align-items: center; justify-content: center; color: #6b7280;">
                        📈 3 Completed, 5 Active
                    </div>
                </div>
            </div>

            <!-- Detailed Stats -->
            <div class="stat-card">
                <h3 style="margin: 0 0 24px 0;">Detailed Statistics</h3>
                <div style="overflow-x: auto;">
                    <table style="width: 100%; border-collapse: collapse;">
                        <thead>
                            <tr style="border-bottom: 1px solid #e5e7eb;">
                                <th style="text-align: left; padding: 12px 16px; font-weight: 600;">Campaign</th>
                                <th style="text-align: left; padding: 12px 16px; font-weight: 600;">Goal</th>
                                <th style="text-align: left; padding: 12px 16px; font-weight: 600;">Raised</th>
                                <th style="text-align: left; padding: 12px 16px; font-weight: 600;">Donors</th>
                                <th style="text-align: left; padding: 12px 16px; font-weight: 600;">Completion</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr style="border-bottom: 1px solid #f3f4f6;">
                                <td style="padding: 12px 16px;">Emergency Care Fund</td>
                                <td style="padding: 12px 16px;">$15,000</td>
                                <td style="padding: 12px 16px; font-weight: 600; color: #10b981;">$8,450</td>
                                <td style="padding: 12px 16px;">142</td>
                                <td style="padding: 12px 16px;">56%</td>
                            </tr>
                            <tr style="border-bottom: 1px solid #f3f4f6;">
                                <td style="padding: 12px 16px;">Education Support</td>
                                <td style="padding: 12px 16px;">$20,000</td>
                                <td style="padding: 12px 16px; font-weight: 600; color: #10b981;">$12,300</td>
                                <td style="padding: 12px 16px;">89</td>
                                <td style="padding: 12px 16px;">61%</td>
                            </tr>
                            <tr style="border-bottom: 1px solid #f3f4f6;">
                                <td style="padding: 12px 16px;">Community Relief</td>
                                <td style="padding: 12px 16px;">$25,000</td>
                                <td style="padding: 12px 16px; font-weight: 600; color: #10b981;">$25,000</td>
                                <td style="padding: 12px 16px;">203</td>
                                <td style="padding: 12px 16px; color: #10b981; font-weight: 600;">100%</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- Payments Section -->
        <div id="payments" class="section">
            <h2 style="font-size: 24px; font-weight: bold; margin: 0 0 32px 0;">Payment Methods</h2>
            
            <!-- Crypto Payment Section -->
            <div class="payment-grid">
                <!-- BEP20 Payment -->
                <div class="payment-card">
                    <div class="payment-header">
                        <div class="payment-info">
                            <div class="payment-icon" style="background: #fef3c7; color: #d97706;">₿</div>
                            <div class="payment-details">
                                <h3>BEP20 (BSC)</h3>
                                <p>Binance Smart Chain Network</p>
                            </div>
                        </div>
                        <span class="status-badge">Active</span>
                    </div>
                    
                    <div class="qr-container">
                        <div class="qr-code">QR Code</div>
                        <p class="qr-text">Scan QR code or copy address below:</p>
                    </div>
                    
                    <div class="address-container">
                        <div class="address-info">
                            <p class="address-label">BEP20 Address:</p>
                            <p class="address-value" id="bep20-address">0x742d35Cc6634C0532925a3b8D4C9db4C4C4b8c2d</p>
                        </div>
                        <button class="copy-btn" onclick="copyAddress('bep20')">Copy</button>
                    </div>
                </div>

                <!-- TRC20 Payment -->
                <div class="payment-card">
                    <div class="payment-header">
                        <div class="payment-info">
                            <div class="payment-icon" style="background: #fecaca; color: #dc2626;">T</div>
                            <div class="payment-details">
                                <h3>TRC20 (TRON)</h3>
                                <p>TRON Network</p>
                            </div>
                        </div>
                        <span class="status-badge">Active</span>
                    </div>
                    
                    <div class="qr-container">
                        <div class="qr-code">QR Code</div>
                        <p class="qr-text">Scan QR code or copy address below:</p>
                    </div>
                    
                    <div class="address-container">
                        <div class="address-info">
                            <p class="address-label">TRC20 Address:</p>
                            <p class="address-value" id="trc20-address">TQn9Y2khEsLJW1ChVWFMSMeRDow5KcbLSE</p>
                        </div>
                        <button class="copy-btn" onclick="copyAddress('trc20')">Copy</button>
                    </div>
                </div>
            </div>

            <!-- Traditional Payment Methods -->
            <div class="traditional-payments">
                <h3 style="margin: 0 0 24px 0;">Traditional Payment Methods</h3>
                <div class="payment-methods">
                    <div class="payment-method">
                        <div class="method-icon" style="background: #dbeafe; color: #2563eb;">💳</div>
                        <h4 class="method-title">Credit Cards</h4>
                        <p class="method-description">Visa, Mastercard, Amex</p>
                        <span class="status-badge">Active</span>
                    </div>
                    
                    <div class="payment-method">
                        <div class="method-icon" style="background: #f3e8ff; color: #8b5cf6;">🏦</div>
                        <h4 class="method-title">Bank Transfer</h4>
                        <p class="method-description">Direct bank deposits</p>
                        <span class="status-badge">Active</span>
                    </div>
                    
                    <div class="payment-method">
                        <div class="method-icon" style="background: #dcfce7; color: #16a34a;">📱</div>
                        <h4 class="method-title">Digital Wallets</h4>
                        <p class="method-description">PayPal, Apple Pay, Google Pay</p>
                        <span class="status-badge">Active</span>
                    </div>
                </div>
            </div>

            <!-- Telegram Support Section -->
            <div class="telegram-support">
                <div class="telegram-content">
                    <div class="telegram-info">
                        <h3>Need Help? Contact Support</h3>
                        <p>Get instant support through our Telegram channel</p>
                    </div>
                    <div class="telegram-actions">
                        <div class="telegram-qr">
                            <div class="telegram-qr-code">QR</div>
                            <p class="telegram-qr-text">Scan to join</p>
                        </div>
                        <a href="https://t.me/fundmate_support" target="_blank" rel="noopener noreferrer" class="telegram-btn">
                            <span>📱</span>
                            <span>Open Telegram</span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Create Campaign Modal -->
    <div id="createCampaignModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">Create New Campaign</h3>
                <button class="close-btn" onclick="hideCreateCampaign()">&times;</button>
            </div>
            
            <form class="modal-body" onsubmit="createCampaign(event)">
                <div class="form-group">
                    <label class="form-label">Campaign Title</label>
                    <input type="text" class="form-input" required placeholder="Enter campaign title">
                </div>
                
                <div class="form-group">
                    <label class="form-label">Description</label>
                    <textarea class="form-input form-textarea" required placeholder="Describe your campaign..."></textarea>
                </div>
                
                <div class="form-grid">
                    <div class="form-group">
                        <label class="form-label">Funding Goal ($)</label>
                        <input type="number" class="form-input" required min="100" placeholder="10000">
                    </div>
                    
                    <div class="form-group">
                        <label class="form-label">Category</label>
                        <select class="form-input" required>
                            <option value="">Select category</option>
                            <option value="healthcare">Healthcare</option>
                            <option value="education">Education</option>
                            <option value="community">Community</option>
                            <option value="emergency">Emergency</option>
                            <option value="environment">Environment</option>
                        </select>
                    </div>
                </div>
                
                <div class="form-group">
                    <label class="form-label">End Date</label>
                    <input type="date" class="form-input" required>
                </div>
                
                <div class="modal-footer">
                    <button type="button" class="btn-secondary" onclick="hideCreateCampaign()">Cancel</button>
                    <button type="submit" class="btn-primary">Create Campaign</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Floating Action Button -->
    <button class="fab tooltip" onclick="showCreateCampaign()">
        <span>+</span>
        <span class="tooltiptext">Create Campaign</span>
    </button>

    <!-- Notification -->
    <div id="notification" class="notification bounce-in">
        <span>✓</span>
        <span id="notificationText">Success!</span>
    </div>

    <script>
        // Navigation
        function showSection(sectionName) {
            // Hide all sections
            document.querySelectorAll('.section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionName).classList.add('active');
            
            // Update navigation
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            event.target.classList.add('active');
        }

        // Create Campaign Modal
        function showCreateCampaign() {
            document.getElementById('createCampaignModal').classList.add('active');
        }

        function hideCreateCampaign() {
            document.getElementById('createCampaignModal').classList.remove('active');
        }

        function createCampaign(event) {
            event.preventDefault();
            showNotification('Campaign created successfully!');
            hideCreateCampaign();
        }

        // Copy Address Function
        function copyAddress(type) {
            const addressId = type + '-address';
            const address = document.getElementById(addressId).textContent;
            
            if (navigator.clipboard) {
                navigator.clipboard.writeText(address).then(() => {
                    showNotification(`${type.toUpperCase()} address copied to clipboard!`);
                }).catch(() => {
                    fallbackCopy(address, type);
                });
            } else {
                fallbackCopy(address, type);
            }
        }

        function fallbackCopy(text, type) {
            const textArea = document.createElement('textarea');
            textArea.value = text;
            document.body.appendChild(textArea);
            textArea.select();
            document.execCommand('copy');
            document.body.removeChild(textArea);
            showNotification(`${type.toUpperCase()} address copied to clipboard!`);
        }

        // Show Telegram Section
        function showTelegramSection() {
            showSection('payments');
            setTimeout(() => {
                document.querySelector('.telegram-support').scrollIntoView({ 
                    behavior: 'smooth' 
                });
            }, 100);
        }

        // Enhanced Notification System
        function showNotification(message, type = 'success') {
            const notification = document.getElementById('notification');
            const notificationText = document.getElementById('notificationText');
            
            // Remove existing classes
            notification.className = 'notification bounce-in active';
            
            // Add type-specific styling
            if (type === 'success') {
                notification.style.background = 'linear-gradient(135deg, #10b981, #34d399)';
                notification.innerHTML = '<span>✓</span><span id="notificationText">' + message + '</span>';
            } else if (type === 'info') {
                notification.style.background = 'linear-gradient(135deg, #3b82f6, #60a5fa)';
                notification.innerHTML = '<span>ℹ</span><span id="notificationText">' + message + '</span>';
            } else if (type === 'warning') {
                notification.style.background = 'linear-gradient(135deg, #f59e0b, #fbbf24)';
                notification.innerHTML = '<span>⚠</span><span id="notificationText">' + message + '</span>';
            }
            
            // Add micro bounce animation
            setTimeout(() => {
                notification.classList.add('micro-bounce');
            }, 100);
            
            setTimeout(() => {
                notification.classList.remove('active');
                notification.classList.remove('micro-bounce');
            }, 4000);
        }

        // Real-time updates simulation
        function simulateRealTimeUpdates() {
            setInterval(() => {
                // Update Emergency Care Fund
                const ecProgress = document.getElementById('ec-progress');
                const ecAmount = document.getElementById('ec-amount');
                const currentWidth = parseInt(ecProgress.style.width) || 56;
                
                if (currentWidth < 100) {
                    const increment = Math.random() * 2;
                    const newWidth = Math.min(currentWidth + increment, 100);
                    ecProgress.style.width = newWidth + '%';
                    
                    const newAmount = Math.floor((newWidth / 100) * 15000);
                    ecAmount.textContent = `$${newAmount.toLocaleString()}`;
                }

                // Update Education Support
                const edProgress = document.getElementById('ed-progress');
                const edAmount = document.getElementById('ed-amount');
                const currentWidthEd = parseInt(edProgress.style.width) || 61;
                
                if (currentWidthEd < 100) {
                    const increment = Math.random() * 1.5;
                    const newWidth = Math.min(currentWidthEd + increment, 100);
                    edProgress.style.width = newWidth + '%';
                    
                    const newAmount = Math.floor((newWidth / 100) * 20000);
                    edAmount.textContent = `$${newAmount.toLocaleString()}`;
                }

                // Update dashboard stats
                updateDashboardStats();
                
                // Show real-time notifications
                if (Math.random() > 0.85) {
                    showRealTimeNotification();
                }
            }, 3000);
        }

        function updateDashboardStats() {
            // Update total raised amount
            const totalRaisedElement = document.getElementById('totalRaised');
            const currentAmount = parseInt(totalRaisedElement.textContent.replace('$', '').replace(',', ''));
            const increment = Math.floor(Math.random() * 50) + 10;
            const newAmount = currentAmount + increment;
            totalRaisedElement.textContent = `$${newAmount.toLocaleString()}`;

            // Update total donors count
            const totalDonorsElement = document.getElementById('totalDonors');
            const currentCount = parseInt(totalDonorsElement.textContent.replace(',', ''));
            if (Math.random() > 0.7) {
                totalDonorsElement.textContent = (currentCount + 1).toLocaleString();
            }
        }

        function showRealTimeNotification() {
            const notifications = [
                { message: '🎉 New donation received: $50', type: 'success' },
                { message: '💝 Someone just donated $25', type: 'success' },
                { message: '🚀 Campaign goal 75% reached!', type: 'info' },
                { message: '👥 New supporter joined', type: 'info' },
                { message: '💰 $100 donation received', type: 'success' },
                { message: '🎯 Milestone achieved!', type: 'info' },
                { message: '⭐ Campaign featured!', type: 'warning' },
                { message: '🔥 Trending campaign!', type: 'warning' }
            ];
            
            const randomNotification = notifications[Math.floor(Math.random() * notifications.length)];
            showNotification(randomNotification.message, randomNotification.type);
            
            // Add visual feedback to relevant elements
            const elements = document.querySelectorAll('.pulse');
            elements.forEach(el => {
                el.classList.add('micro-bounce');
                setTimeout(() => {
                    el.classList.remove('micro-bounce');
                }, 600);
            });
        }

        // Initialize real-time updates when page loads
        document.addEventListener('DOMContentLoaded', function() {
            simulateRealTimeUpdates();
        });

        // Close modal when clicking outside
        document.getElementById('createCampaignModal').addEventListener('click', function(e) {
            if (e.target === this) {
                hideCreateCampaign();
            }
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'98615f8e242c47d4',t:'MTc1OTA0MjkyNi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
# fundmate.
