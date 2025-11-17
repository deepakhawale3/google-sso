## Create .env file and add database credentials. 

## Create DB and run - php artisan migrate 

## Run - composer install to generate vendor folder. 

## Please add below lines in .env 

GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_REDIRECT=http://localhost:8000/auth/google/callback

## Configure Google Credentials

Go to:
👉 https://console.cloud.google.com/apis/credentials

Create OAuth Client ID → Web Application