# Coffee Platform

A modern platform designed to connect coffee workers with coffee shops and provide employment services for workers in the coffee industry, also provides a coffee makers devices shop.

## Project Environment

| Layer    | Version |
|----------|---------|
| PHP      | 8.3+    |
| Laravel  | 12.0+   |
| Filament | 3.3+    |
| Livewire | 3.0+    |
| Lunar    | 1.3     |
| Redis    | latest  |
| MySQL    | 8+      |

## Project Stack

| Area           | Technology          |
|----------------|---------------------|
| Backend        | Laravel 12          |
| Architecture   | InterNACHI/modular  |
| Ecommerce      | Lunar 1.3           |
| Admin Panel    | Filament 3.3        |
| Authentication | Laravel Sanctum     |
| Permissions    | Spatie Permissions  |
| Task Queue     | Redis               |
| Payments       | Moyasar/Stripe      |

## Features

### Version 1 Modules
- **Ecommerce**: Complete e-commerce functionality powered by Lunar
- **Hiring**: Employment services for workers and coffee shops

## Installation

### Prerequisites
- PHP 8.3 or higher
- Composer
- Node.js and npm
- MySQL 8+ or SQLite
- Redis (for queue processing)

### Setup

1. **Clone the repository**
```bash
git clone <repository-url>
cd coffee-platform
```

2. **Run the setup script**
```bash
composer run setup
```

This script will:
- Install PHP dependencies via Composer
- Create the `.env` file from `.env.example`
- Generate the application key
- Run database migrations
- Install Node dependencies
- Build frontend assets

### Manual Setup Alternative

```bash
# Install PHP dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run database migrations
php artisan migrate

# Install Node dependencies
npm install

# Build frontend assets
npm run build
```

## Development

### Starting the Development Server

Run all services with a single command:
```bash
composer run dev
```

This will start:
- Laravel development server (port 8000)
- Queue listener for background jobs
- Pail for log monitoring
- Vite for assets development

### Alternative: Without Logs/Pail
```bash
composer run wdev
```

### Building Assets
```bash
npm run dev    # Development build with hot reload
npm run build  # Production build
```

## Testing

Run the test suite:
```bash
composer run test
```

Or run tests directly:
```bash
php artisan test
```

## License

This project is licensed under the MIT License.

## Support

For issues or questions, please create an issue in the repository.
