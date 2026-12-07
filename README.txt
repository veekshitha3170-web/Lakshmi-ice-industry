LAKSHMI ICE INDUSTRY — Website Source Code

Live website: https://lakshmiiceindustry.free.je

Project overview
A responsive business website for Lakshmi Ice Industry, a block-ice supplier based in Eluru District, Andhra Pradesh, India. The site provides business information, product/service details, contact options, a customer enquiry form, and an admin dashboard for managing enquiries.

Technology stack
- PHP
- MySQL
- HTML and CSS
- PDO for database access

Important setup notes
1. Create a MySQL database and import database.sql (on shared hosting, create the database in the hosting control panel first; import only the tables if your host does not permit CREATE DATABASE).
2. Copy config.example.php to config.php.
3. Edit config.php with your own database host, port, database name, username, and password.
4. Upload the project files to a PHP-enabled web host. GitHub Pages does not execute PHP or connect to MySQL.
5. For security, do not commit config.php, database passwords, or other secrets.
6. The one-time setup_admin.php installer is intentionally excluded from this public source package. Create/manage the admin account using your hosting-side setup instructions and remove any installer from the public server after setup.

Repository security
The production config.php is not included. Use config.example.php as a template and keep real credentials private.
