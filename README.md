# Elvin SpreeCommerce

This is a Spree Commerce application.

## Prerequisites

* Ruby 3.x
* Postgresql
* Redis (for Action Cable / optional sidekiq)
* ImageMagick (for image processing)

## Setup

1.  **Install Dependencies**

    ```bash
    bundle install
    ```

2.  **Database Setup**

    Configure your `config/database.yml` if needed, then run:

    ```bash
    bin/rails db:create db:migrate
    ```

3.  **Seed Data**

    To load the default Spree data (Countries, Zones, Roles, etc.):

    ```bash
    bin/rails db:seed
    ```

    To load Spree Sample Data (Products, Taxons, etc.) for development:

    ```bash
    bin/rails spree_sample:load
    ```

4.  **Admin User**

    When seeding validation data, a default admin user is usually created:
    *   **Email:** `spree@example.com`
    *   **Password:** `spree123`

## Running the Application

```bash
bin/dev
# or
bin/rails server
```

Visit `http://localhost:3000`

## Demo features
1. Checkout order and completed transaction:
https://www.loom.com/share/0268a8df20864ae3a57297f1018bc7a3

2. Customize UI store front landing page:
https://www.loom.com/share/d1d258dbd51c48ecb31acf7fbb7757d3

## Testing

```bash
bin/rspec
```
