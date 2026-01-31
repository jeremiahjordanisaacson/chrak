# Chrak

A web-based time tracking application for managing billable hours. Built with PHP, MySQL, and Bootstrap.

## Overview

Chrak is a simple yet effective time tracking tool designed for freelancers, consultants, and professionals who need to track billable hours. The application provides a clean interface for clocking in and out, with automatic time calculations.

## Features

- **Time Clock Interface**: Simple click-to-clock functionality
- **Billable Hours Tracking**: Set your hourly rate and track earnings
- **Persistent Storage**: MySQL database backend for reliable data storage
- **Responsive Design**: Bootstrap-powered UI that works on desktop and mobile
- **Real-time Updates**: AJAX-powered time entries without page refresh
- **Sandstorm Compatible**: Can be deployed on Sandstorm.io platform

## Tech Stack

- **Backend**: PHP 5.6+
- **Database**: MySQL / MariaDB
- **Frontend**:
  - HTML5
  - Bootstrap 3.3.2
  - jQuery
  - Font Awesome icons
- **Architecture**: Traditional LAMP stack

## Getting Started

### Prerequisites

- PHP 5.6 or higher
- MySQL 5.5+ or MariaDB
- Apache or Nginx web server
- PDO PHP extension enabled

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/frigginglorious/chrak.git
   ```

2. Navigate to the project directory:
   ```bash
   cd chrak
   ```

3. Configure your database connection in `index.php`:
   ```php
   $username = 'your_username';
   $password = 'your_password';
   $host = 'localhost';
   ```

4. Set up your web server to serve the project directory

5. Access the application through your web browser

### Database Setup

The application automatically creates the necessary database table on first run:

```sql
CREATE TABLE time (
    id INT NOT NULL AUTO_INCREMENT,
    time DATE NOT NULL,
    inout BOOLEAN NOT NULL,
    PRIMARY KEY (id)
);
```

## Usage

1. **Set Hourly Rate**: Enter your hourly rate in the input field at the top
2. **Clock In/Out**: Click the "Time Start" button to record time entries
3. **View History**: Time entries appear in the table below
4. **Track Earnings**: The application calculates total amounts based on tracked time

## Project Structure

```
chrak/
├── index.php                    # Main application entry point
├── addTime.php                  # AJAX endpoint for adding time entries
├── exindex.php                  # Extended/experimental index file
├── time.js                      # Client-side JavaScript for time tracking
├── jquery.min.js                # jQuery library
├── bootstrap-3.3.2-dist/        # Bootstrap framework files
│   ├── css/
│   │   └── bootstrap.min.css
│   └── js/
│       └── bootstrap.min.js
├── README                       # Legacy readme file
└── README.md                    # This file
```

## API Endpoints

### POST /addTime.php

Records a new time entry.

**Response**: Returns the timestamp of the recorded entry.

## Configuration

### Environment Variables (Sandstorm)

When deployed on Sandstorm, the following headers are available:
- `HTTP_X_SANDSTORM_USERNAME`: Current user's display name
- `HTTP_X_SANDSTORM_USER_ID`: Stable user identifier
- `HTTP_X_SANDSTORM_PERMISSIONS`: User permission level

## Development

### Running Locally

1. Start your local PHP development server:
   ```bash
   php -S localhost:8000
   ```

2. Ensure MySQL is running and accessible

3. Open `http://localhost:8000` in your browser

### Making Changes

- Frontend styling: Modify Bootstrap classes or add custom CSS
- Time logic: Update `time.js` for client-side behavior
- Backend logic: Modify PHP files for server-side changes

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Security Considerations

- Update database credentials before deploying to production
- Consider implementing user authentication
- Use prepared statements for all database queries
- Enable HTTPS in production

## License

This project is open source and available for use and modification.

## Acknowledgments

- Bootstrap team for the CSS framework
- jQuery team for the JavaScript library
- Font Awesome for the icon set
