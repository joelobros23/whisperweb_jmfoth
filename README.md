# WhisperWeb - L5PCCGJ

[![WhisperWeb Build Status](https://github.com/your-org/whisperweb-l5pccgj/actions/workflows/ci.yml/badge.svg)](https://github.com/your-org/whisperweb-l5pccgj/actions/workflows/ci.yml)
[![WhisperWeb Test Coverage](https://coveralls.io/repos/github/your-org/whisperweb-l5pccgj/badge.svg?branch=main)](https://coveralls.io/github/your-org/whisperweb-l5pccgj?branch=main)
[![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-brightgreen.svg)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/rails-7.0.8-blue.svg)](https://rubyonrails.org/)
[![PostgreSQL](https://img.shields.io/badge/database-PostgreSQL-blue.svg)](https://www.postgresql.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Dependency Status](https://www.versioneye.com/user/projects/603415e6191c4d0017166e4a/badge.svg?style=flat-square)](https://www.versioneye.com/user/projects/603415e6191c4d0017166e4a)
[![Code Climate](https://codeclimate.com/github/your-org/whisperweb-l5pccgj/badges/gpa.svg)](https://codeclimate.com/github/your-org/whisperweb-l5pccgj)

---

## Table of Contents

*   [About WhisperWeb - L5PCCGJ](#about-whisperweb---l5pccgj)
*   [Key Features](#key-features)
*   [Technology Stack](#technology-stack)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Database Setup](#database-setup)
    *   [Environment Variables](#environment-variables)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
    *   [Pre-compiling Assets (Production)](#pre-compiling-assets-production)
*   [Usage Guide](#usage-guide)
    *   [User Registration & Authentication](#user-registration--authentication)
    *   [Sending Ephemeral Whispers](#sending-ephemeral-whispers)
    *   [Creating and Joining Private Channels](#creating-and-joining-private-channels)
    *   [Real-time Interactions](#real-time-interactions)
    *   [Media Sharing](#media-sharing)
    *   [Admin Panel](#admin-panel)
*   [Architecture Overview](#architecture-overview)
    *   [MVC Pattern](#mvc-pattern)
    *   [Action Cable for Real-time](#action-cable-for-real-time)
    *   [Active Job & Sidekiq for Background Processing](#active-job--sidekiq-for-background-processing)
    *   [Active Storage for File Uploads](#active-storage-for-file-uploads)
    *   [Database Schema Highlights](#database-schema-highlights)
*   [Roadmap](#roadmap)
*   [Security Considerations](#security-considerations)
*   [Contributing](#contributing)
    *   [Code of Conduct](#code-of-conduct)
    *   [How to Contribute](#how-to-contribute)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
    *   [Development Workflow](#development-workflow)
    *   [Testing Guidelines](#testing-guidelines)
    *   [Code Style Guidelines](#code-style-guidelines)
*   [License](#license)
*   [Contact](#contact)
*   [Acknowledgments](#acknowledgments)

---

## About WhisperWeb - L5PCCGJ

**WhisperWeb - L5PCCGJ** is a cutting-edge, privacy-focused communication platform designed to foster genuine connections through ephemeral messaging and secure community channels. In an era where digital footprints persist indefinitely, WhisperWeb offers a refreshing alternative, empowering users with control over their digital conversations. The 'L5PCCGJ' identifier, initially a project codename signifying "Level 5 Personal Communication & Community Gateway Junction," has evolved into a symbol of our commitment to advanced, secure, and user-centric communication.

Our mission is to create a digital space where users can communicate freely, authentically, and securely, knowing that their messages are designed to fade, leaving no permanent trace unless explicitly preserved. Whether it's a quick thought, a shared moment, or a crucial discussion, WhisperWeb ensures that your communication remains within the bounds you define.

Built atop the robust and scalable Ruby on Rails framework, WhisperWeb leverages modern web technologies to deliver a fluid, real-time, and highly responsive user experience. We prioritize data security, user privacy, and intuitive design, making it the ideal platform for individuals and communities who value discretion and genuine interaction.

This project serves as a comprehensive example of a production-ready Rails application, showcasing best practices in:
*   Real-time communication with Action Cable.
*   Robust user authentication and authorization.
*   Background job processing for improved performance.
*   Secure file storage and management.
*   A modular and maintainable codebase.
*   Comprehensive testing strategies.

Dive into WhisperWeb, where your conversations are yours, and yours alone.

---

## Key Features

WhisperWeb - L5PCCGJ is packed with features designed to provide a secure, engaging, and ephemeral communication experience:

*   **Ephemeral Messaging (Whispers):**
    *   Send direct messages or group messages ("Whispers") that are designed to self-destruct after a specified time (e.g., 5 seconds, 1 minute, 1 hour) or after being viewed a certain number of times.
    *   Configurable expiration settings per message, giving users ultimate control.
    *   Visual countdown timers for expiring messages to enhance the ephemeral experience.
*   **Secure Private Channels:**
    *   Create and manage private, invite-only communication channels for focused group discussions.
    *   Admins can set channel-specific rules, manage members, and moderate content.
    *   End-to-end encryption (planned for future iteration) to ensure channel privacy.
*   **Real-time Communication with Action Cable:**
    *   Instant message delivery and receipt notifications.
    *   Live typing indicators, presence updates (online/offline status).
    *   Real-time updates for channel activities, new messages, and user interactions without page refreshes.
*   **Comprehensive User Authentication & Authorization:**
    *   Secure user registration, login, password recovery, and multi-factor authentication (MFA) via the Devise gem.
    *   Role-based access control (RBAC) using Pundit for granular permissions (e.g., `user`, `moderator`, `admin`).
    *   Account management features, including profile customization, password changes, and account deletion.
*   **Media Sharing:**
    *   Seamlessly share images, short video clips, and documents within direct messages and channels.
    *   Utilizes Active Storage for efficient and secure file uploads to cloud services like Amazon S3, Azure Storage, or Google Cloud Storage.
    *   Ephemeral media – shared files can also be set to expire, complementing the ephemeral text messages.
*   **Rich User Profiles:**
    *   Customizable user profiles with avatars, bios, and privacy settings.
    *   Ability to manage contacts, block users, and mute conversations.
*   **Robust Search Functionality:**
    *   Efficiently search for users, channels, and (non-ephemeral) message content.
    *   Leverages PostgreSQL's full-text search capabilities or dedicated search engines like Elasticsearch/Solr (future integration).
*   **Notifications System:**
    *   In-app notifications for new messages, channel invites, and other relevant activities.
    *   Email notifications for critical alerts (e.g., password reset, new channel invites).
    *   Push notifications (future integration) for mobile applications.
*   **Admin Dashboard:**
    *   A powerful administration interface (powered by ActiveAdmin or a custom solution) for managing users, channels, content, and system settings.
    *   Tools for moderation, user suspension, content review, and auditing.
*   **Internationalization (I18n):**
    *   Support for multiple languages, making WhisperWeb accessible to a global audience.
    *   Easy translation of all user-facing text and messages.
*   **RESTful API Endpoints:**
    *   Well-documented API endpoints to facilitate integration with potential mobile applications or third-party services.
    *   Ensures consistent and secure data exchange.

---

## Technology Stack

WhisperWeb - L5PCCGJ is built with a modern, high-performance technology stack:

*   **Backend Framework:** Ruby on Rails 7.0.8
    *   **Ruby Version:** 3.2.2
    *   **Web Server:** Puma
    *   **Authentication:** Devise
    *   **Authorization:** Pundit
    *   **Real-time Communication:** Action Cable
    *   **Background Jobs:** Active Job with Sidekiq
    *   **File Storage:** Active Storage
    *   **API Management:** Jbuilder (for JSON responses)
    *   **Admin Interface:** ActiveAdmin (or a custom solution)
    *   **Testing:** RSpec, Capybara, FactoryBot
    *   **Code Quality:** RuboCop, Brakeman
*   **Database:** PostgreSQL 14+
    *   Chosen for its robustness, reliability, and advanced features like JSONB and full-text search.
*   **Caching & Background Job Broker:** Redis
    *   Used by Sidekiq for managing background jobs and by Rails for caching frequently accessed data.
*   **Frontend:**
    *   **HTML:** ERB templates
    *   **CSS Framework:** TailwindCSS (for utility-first styling)
    *   **JavaScript Framework:** Stimulus.js (for lightweight, organized JS behavior)
    *   **Bundler:** Webpacker (for managing frontend assets and JavaScript modules, transitioning towards jsbundling-rails and cssbundling-rails)
*   **Dependency Management:**
    *   **Ruby:** Bundler
    *   **JavaScript:** Yarn
*   **Deployment (Production examples):** Heroku, AWS EC2, DigitalOcean Droplets
*   **Monitoring & Logging:** Sentry, Lograge (integrated for production logging)

---

## Getting Started

Follow these instructions to get a copy of WhisperWeb - L5PCCGJ up and running on your local machine for development and testing purposes.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version 3.2.2. We recommend using a Ruby version manager like `rbenv` or `RVM`.
    ```bash
    # With rbenv
    rbenv install 3.2.2
    rbenv global 3.2.2
    ```
*   **Rails:** Version 7.0.8.
    ```bash
    gem install rails -v 7.0.8
    ```
*   **PostgreSQL:** Version 14 or higher.
    *   [Download & Install PostgreSQL](https://www.postgresql.org/download/)
    *   Ensure the `psql` command-line tool is available in your PATH.
*   **Node.js:** Latest LTS version.
    *   [Download & Install Node.js](https://nodejs.org/en/download/)
*   **Yarn:** Version 1.22.x or higher.
    ```bash
    npm install --global yarn
    ```
*   **Bundler:** Version 2.x or higher.
    ```bash
    gem install bundler
    ```
*   **Redis:** Version 6 or higher.
    *   [Download & Install Redis](https://redis.io/download/)
    *   Ensure Redis server is running when you launch the application (usually `redis-server` in your terminal).
*   **Git:** For cloning the repository.
    *   [Download & Install Git](https://git-scm.com/downloads)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-org/whisperweb-l5pccgj.git
    cd whisperweb-l5pccgj
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    ```

### Database Setup

1.  **Create PostgreSQL User (if necessary):**
    Ensure you have a PostgreSQL user configured with appropriate permissions. For development, a common practice is to have a user that matches your system username.
    ```bash
    # Example for creating a user (replace 'your_username' with your actual username)
    sudo -u postgres createuser --superuser your_username
    ```

2.  **Create Databases:**
    ```bash
    rails db:create
    ```

3.  **Run Migrations:**
    ```bash
    rails db:migrate
    ```

4.  **Seed Database (Optional):**
    Populate your database with some initial data (e.g., an admin user, sample channels) for testing.
    ```bash
    rails db:seed
    ```
    *Note: The `db:seed` script typically creates a default admin user. Check `db/seeds.rb` for credentials.*

### Environment Variables

WhisperWeb uses environment variables for sensitive configurations and external service keys. We recommend using `dotenv-rails` for managing these variables in development.

1.  **Create a `.env` file:**
    In the root directory of the project, create a file named `.env`.

2.  **Add Required Variables:**
    Populate the `.env` file with necessary variables. A `.env.example` file is provided in the repository to guide you. Here are some common ones:

    ```env
    RAILS_MASTER_KEY=your_rails_master_key # Found in config/master.key
    DATABASE_URL=postgres://user:password@localhost:5432/whisperweb_development
    REDIS_URL=redis://localhost:6379/0
    SECRET_KEY_BASE=a_long_random_string_for_production_env # (auto-generated for development)
    DEVISE_SECRET_KEY=another_long_random_string_for_devise # (auto-generated for development)

    # AWS S3 (for Active Storage, if using S3)
    AWS_ACCESS_KEY_ID=your_aws_access_key_id
    AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
    AWS_REGION=your_aws_region
    AWS_BUCKET=your_aws_bucket_name

    # Optional: for specific external services like email delivery (e.g., SendGrid, Mailgun)
    SENDGRID_API_KEY=your_sendgrid_api_key
    MAILER_SENDER=no-reply@whisperweb.com
    ```
    *For `RAILS_MASTER_KEY`, you can find it in `config/master.key`. For `SECRET_KEY_BASE` and `DEVISE_SECRET_KEY` in development, Rails usually generates temporary ones, but it's good practice to define them explicitly for consistency or if running in a "production-like" dev environment.*

### Running the Application

WhisperWeb requires both the Rails server and a Sidekiq process (for background jobs) to run concurrently.

1.  **Start Redis Server:**
    Ensure your Redis server is running in a separate terminal.
    ```bash
    redis-server
    ```

2.  **Start the Rails Server:**
    In your project directory, start the Rails server.
    ```bash
    rails s
    ```
    The application will typically be available at `http://localhost:3000`.

3.  **Start Sidekiq (Background Jobs):**
    Open another terminal tab or window, navigate to your project directory, and start the Sidekiq worker.
    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    This will process background jobs like ephemeral message deletion, notification sending, and media processing.

Now, you should be able to access WhisperWeb in your web browser!

### Running Tests

To ensure everything is working correctly and before making any contributions, run the test suite:

```bash
bundle exec rspec
```

To check JavaScript tests (if any, using Jest or similar):
```bash
yarn test
```

### Pre-compiling Assets (Production)

For production deployments, you'll need to pre-compile the frontend assets:

```bash
rails assets:precompile
```
This command compiles and minifies your JavaScript and CSS files, making them ready for efficient serving by your web server.

---

## Usage Guide

WhisperWeb - L5PCCGJ is designed for intuitive use, focusing on privacy and ephemeral interactions. Here's a quick guide to its core functionalities:

### User Registration & Authentication

1.  **Sign Up:** Navigate to `http://localhost:3000/users/sign_up` and provide your desired username, email, and a strong password.
2.  **Log In:** After registration, you'll be redirected to the login page (`/users/sign_in`). Use your credentials to access the platform.
3.  **Profile Management:** Once logged in, visit your profile settings to upload an avatar, update your bio, and manage privacy settings.

### Sending Ephemeral Whispers

1.  **Start a New Conversation:** From your dashboard, click on "New Whisper" or select an existing contact/channel.
2.  **Compose Message:** Type your message in the input field.
3.  **Set Ephemerality:** Crucially, before sending, use the ephemeral settings icon (e.g., a clock or disappearing icon) next to the input box. Here, you can define:
    *   **Time-based Expiration:** Messages disappear after `X` seconds/minutes/hours.
    *   **View-based Expiration:** Messages disappear after being viewed `Y` times by recipients.
4.  **Send:** Hit send, and watch your message embark on its temporary journey! Recipients will see a countdown or view counter.

### Creating and Joining Private Channels

1.  **Create Channel:** On your dashboard, look for "Create Channel." You'll need to provide a channel name, description, and decide if it's invite-only (highly recommended for privacy).
2.  **Invite Members:** Once a channel is created, you (as the creator/admin) can invite other WhisperWeb users by their usernames or email addresses. Invited users will receive a notification.
3.  **Join Channel:** If invited, simply accept the invitation from your notifications, and the channel will appear in your list.
4.  **Channel Roles:** Within channels, you might have roles like "Member," "Moderator," or "Admin," each with specific permissions (e.g., inviting, kicking members, pinning messages).

### Real-time Interactions

*   **Live Chat:** All messages in DMs and channels are delivered instantly, thanks to Action Cable.
*   **Typing Indicators:** See when your contacts are typing a response, enhancing the real-time feel.
*   **Presence:** Easily see who is online and available for a whisper.

### Media Sharing

*   **Upload:** In any conversation or channel, click the attachment icon to upload images, videos, or documents.
*   **Ephemeral Media:** Media files can also be configured with ephemeral settings, disappearing alongside text messages.

### Admin Panel

If you have administrator privileges (e.g., the user created by `rails db:seed` initially), you can access the admin panel at `http://localhost:3000/admin`.
*   **User Management:** Review, suspend, or delete user accounts.
*   **Channel Management:** Oversee and moderate public and private channels.
*   **Content Review:** Access tools for reviewing reported content.
*   **System Settings:** Configure global application settings.

---

## Architecture Overview

WhisperWeb - L5PCCGJ adheres to a modern, scalable, and maintainable architectural pattern built upon the Ruby on Rails framework.

### MVC Pattern

At its core, Rails employs the Model-View-Controller (MVC) architectural pattern:

*   **Models (Active Record):** Handle data logic, database interactions, validations, and associations. Examples include `User`, `Channel`, `Message`, `Attachment`. They define the business rules and data structure.
*   **Views (ERB & Stimulus.js):** Render the user interface. Our views are primarily HTML templates (`.html.erb`) styled with TailwindCSS and enhanced with client-side interactivity using Stimulus.js controllers for lightweight, declarative JavaScript.
*   **Controllers (Action Controller):** Act as intermediaries between models and views. They process incoming requests, interact with models to fetch or save data, and prepare data for the views. For example, `MessagesController` handles sending and receiving messages.

### Action Cable for Real-time

Action Cable is a full-stack framework for integrating WebSockets with Rails applications.

*   **Channels:** Defined as `ApplicationCable::Channel` subclasses, they encapsulate specific real-time functionalities (e.g., `ChatChannel`, `NotificationsChannel`).
*   **Consumers:** Frontend JavaScript code (`app/javascript/channels/`) subscribes to these channels, allowing the server to push updates directly to connected clients without polling.
*   **Seamless Integration:** Action Cable is deeply integrated with the Rails ecosystem, making it easy to broadcast updates from models or background jobs to subscribed clients, crucial for live chat, typing indicators, and presence.

### Active Job & Sidekiq for Background Processing

For tasks that are time-consuming, resource-intensive, or can be deferred, WhisperWeb uses Active Job with Sidekiq.

*   **Active Job:** Provides a common interface for queueing and running jobs, abstracting away the specific queueing backend.
*   **Sidekiq:** An efficient background processing framework for Ruby, powered by Redis. It handles:
    *   **Ephemeral Message Deletion:** A `DestroyMessageJob` is enqueued for each ephemeral message upon creation, scheduled to execute when the message expires.
    *   **Media Processing:** Resizing images, transcoding videos, generating thumbnails.
    *   **Email Notifications:** Sending welcome emails, password reset links, and other notifications.
    *   **Data Archiving:** Periodically moving old, expired data to cold storage.

### Active Storage for File Uploads

Active Storage simplifies file uploads and management.

*   **Cloud Storage:** Configured to integrate with cloud storage services (e.g., Amazon S3, Google Cloud Storage, Azure Storage) for reliable and scalable file storage. This ensures that media files are not stored directly on the application server, facilitating horizontal scaling.
*   **Direct Uploads:** Supports direct uploads from the client to the cloud storage provider, bypassing the Rails application server for improved performance and reduced load.
*   **Image Variants:** Generates different variants (e.g., thumbnails, resized images) for uploaded images on the fly or as background jobs.

### Database Schema Highlights

The PostgreSQL database schema is designed to support the core features:

*   **`users` table:** Stores user credentials (via Devise), profile information, and preferences.
*   **`channels` table:** Manages chat groups, including type (private/public), name, description, and admin user.
*   **`channel_memberships` table:** A join table linking users to channels, defining roles (member, moderator, admin) within each channel.
*   **`messages` table:** Stores message content, sender, timestamp, and crucially, `expires_at` and `view_limit` columns for ephemerality, along with `message_type` (text, image, video).
*   **`attachments` table:** Utilizes Active Storage's polymorphic association to link files to messages or other records.
*   **`notifications` table:** Stores in-app notifications for users, tracking read status.
*   **`conversations` table:** For direct 1-to-1 chats, allowing for easier retrieval of message history between two users.

Appropriate indexing is applied to frequently queried columns to ensure optimal database performance.

---

## Roadmap

WhisperWeb - L5PCCGJ is continually evolving. Here are some key features and enhancements planned for future development:

*   **End-to-End Encryption (E2EE):** Implement robust client-side encryption for messages and media, ensuring only the sender and intended recipients can read the content.
*   **Video & Voice Calling:** Integrate WebRTC for secure, ephemeral video and voice calls within direct messages and channels.
*   **Advanced Ephemeral Controls:**
    *   "Burn after reading" options with read receipts and immediate deletion.
    *   One-time viewable media.
    *   Screenshot detection/prevention mechanisms (client-side warnings).
*   **Mobile Applications:** Develop native iOS and Android applications using React Native or Flutter, leveraging the existing RESTful API.
*   **Multi-Device Synchronization:** Seamlessly synchronize conversations and settings across multiple devices.
*   **User Blocking & Reporting:** Enhance existing features for robust user moderation and safety.
*   **Customizable Themes & UI:** Allow users to personalize their WhisperWeb experience with different themes and layout options.
*   **Bot Integration:** Enable third-party bot integrations for enhanced channel functionality (e.g., polls, reminders).
*   **Performance Optimizations:** Continuous efforts to optimize database queries, caching strategies, and frontend rendering for even faster response times.
*   **Accessibility Improvements:** Adherence to WCAG standards to ensure WhisperWeb is usable by everyone.
*   **Advanced Search & Filtering:** More sophisticated search capabilities with filters for dates, users, and content types.

---

## Security Considerations

Security is paramount for WhisperWeb - L5PCCGJ, especially given its focus on private and ephemeral communication. We implement a multi-layered security approach:

*   **Standard Rails Security:**
    *   **CSRF Protection:** Built-in Cross-Site Request Forgery protection.
    *   **XSS Prevention:** Automatic HTML escaping to prevent Cross-Site Scripting attacks.
    *   **SQL Injection Prevention:** Use of Active Record query methods to prevent SQL injection vulnerabilities.
    *   **Secure Session Management:** HTTP-only, secure cookies for session IDs.
*   **Authentication & Authorization:**
    *   **Devise:** Uses industry-standard practices for password hashing (bcrypt), session management, and account recovery.
    *   **Pundit:** Implements granular, role-based authorization to ensure users only access resources they are permitted to.
    *   **Multi-Factor Authentication (MFA):** Supports MFA integration for an extra layer of account security.
*   **Data Encryption:**
    *   **Data in Transit:** All communication between clients and the server is encrypted using TLS/SSL (HTTPS) to prevent eavesdropping.
    *   **Data at Rest:** Database storage and cloud storage for Active Storage (e.g., S3) are configured for encryption at rest.
*   **Ephemeral Nature:** The core feature of ephemeral messages inherently contributes to privacy by reducing the long-term persistence of sensitive data. Background jobs ensure timely and permanent deletion of expired messages and media.
*   **Regular Updates:** Dependencies (gems, Node packages) are regularly updated to patch known security vulnerabilities. Automated tools like Brakeman and Dependabot are used for continuous security scanning.
*   **Content Moderation:** Tools in the admin dashboard allow for reviewing and acting upon reported content or malicious users.
*   **Environment Variable Management:** Sensitive credentials and API keys are stored as environment variables and never committed directly to the repository.
*   **Rate Limiting:** Implemented for login attempts and API endpoints to mitigate brute-force attacks and abuse.
*   **Input Validation:** Strict server-side validation on all user inputs to prevent malicious data injection.

---

## Contributing

We welcome contributions from the community to make WhisperWeb - L5PCCGJ even better! Whether it's reporting bugs, suggesting features, or submitting code, your help is invaluable.

### Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `whisperweb-l5pccgj` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/YOUR_USERNAME/whisperweb-l5pccgj.git
    cd whisperweb-l5pccgj
    ```
3.  **Create a New Branch:** Create a new branch for your feature or bug fix. Use descriptive names like `feature/add-dark-mode` or `bugfix/login-error`.
    ```bash
    git checkout -b feature/your-awesome-feature
    ```
4.  **Make Your Changes:** Implement your feature or fix the bug. Remember to follow the [Code Style Guidelines](#code-style-guidelines).
5.  **Write Tests:** Add or update tests to cover your changes. This is crucial for maintaining the quality and stability of the project. Refer to the [Testing Guidelines](#testing-guidelines).
6.  **Run Tests & Linters:** Before committing, ensure all tests pass and your code adheres to our style guides.
    ```bash
    bundle exec rspec # For Ruby tests
    bundle exec rubocop # For Ruby code style
    yarn test # For JavaScript tests (if any)
    ```
7.  **Commit Your Changes:** Write clear, concise commit messages. A good commit message explains *what* changed and *why*.
    ```bash
    git commit -m "feat: Add dark mode toggle for user preferences"
    ```
8.  **Push to Your Fork:** Push your branch to your forked repository on GitHub.
    ```bash
    git push origin feature/your-awesome-feature
    ```
9.  **Open a Pull Request (PR):**
    *   Go to the original `whisperweb-l5pccgj` repository on GitHub.
    *   You should see a prompt to create a new Pull Request from your recently pushed branch.
    *   Provide a detailed description of your changes, referencing any related issues.
    *   Ensure your PR targets the `main` branch.

### Reporting Bugs & Suggesting Features

*   **Bugs:** If you find a bug, please open an issue on our [GitHub Issue Tracker](https://github.com/your-org/whisperweb-l5pccgj/issues). Provide a clear, detailed description, steps to reproduce, expected behavior, and your environment (OS, browser, Ruby/Rails versions).
*   **Feature Requests:** Have an idea for a new feature? Open an issue on the [GitHub Issue Tracker](https://github.com/your-org/whisperweb-l5pccgj/issues) to discuss it. Describe the feature, its benefits, and potential implementation ideas.

### Development Workflow

We follow a feature-branch workflow. All development happens in dedicated branches, which are then merged into `main` via pull requests after review and CI/CD checks.

### Testing Guidelines

*   All new features and bug fixes must include corresponding tests.
*   Use RSpec for Ruby unit, integration, and feature tests.
*   Use FactoryBot for creating test data.
*   Aim for high test coverage, focusing on critical paths and complex logic.
*   Ensure tests are independent, fast, and reliable.

### Code Style Guidelines

*   **Ruby:** Adhere to the [Ruby Style Guide](https://rubystyle.guide/) and ensure your code passes `bundle exec rubocop`.
*   **JavaScript:** Follow a consistent style (e.g., using ESLint with a standard configuration like Airbnb).
*   **HTML/CSS:** Use clear, semantic HTML and follow TailwindCSS best practices for styling.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE.md) file for details.

---

## Contact

For any questions, discussions, or further information, feel free to reach out:

*   **Project Maintainer:** [Your Name/Org Name](mailto:your.email@example.com)
*   **GitHub Issues:** [WhisperWeb Issue Tracker](https://github.com/your-org/whisperweb-l5pccgj/issues)

---

## Acknowledgments

We extend our sincere gratitude to:

*   The entire Ruby on Rails core team and community for building such an incredible framework.
*   The creators and maintainers of all the open-source gems and libraries used in this project.
*   Every contributor, tester, and user who helps improve WhisperWeb - L5PCCGJ.
*   Special thanks to the initial conceptualizers of 'L5PCCGJ' for their foundational vision.

Thank you for your interest in WhisperWeb - L5PCCGJ!