# Hospital Management System
Databases Management System Project 

This is a hospital management web application for MNHS. It allows managing patients, appointments, medications, and staff workload. The app is built with Python (Flask) for the backend and HTML/CSS/JS for the frontend.


Setup and Installation
1.	Clone the repository:
git clone https://github.com/hash-gdel/hospital-management-system.git                                                                                                                                   
cd hospital-management-system/MNHS_APP
2.	Create a virtual environment:                                                                                                                                                          
python -m venv venv                                                                                                                                                                        
source venv/bin/activate (Linux / macOS)                                                                                                                                                            
venv\Scripts\activate (Windows)

4.	Install dependencies:
   
pip install flask mysql-connector-python python-dotenv

6.	Set up environment variables by creating a local `.env` file in the `MNHS_APP` directory (do not commit it) with:
   
      MYSQL_HOST=localhost
      
      MYSQL_PORT=3306
      
      MYSQL_DB=lab3
      
      MYSQL_USER=mnhs_user
      
      MYSQL_PASSWORD=YOUR_DATABASE_PASSWORD

8.	Prepare the database. Make sure MySQL is running, then run the following SQL, replacing `YOUR_DATABASE_PASSWORD` with your chosen password (use the same value in `.env`):

      CREATE DATABASE IF NOT EXISTS lab3;
      
      CREATE USER 'mnhs_user'@'localhost' IDENTIFIED BY 'YOUR_DATABASE_PASSWORD';
      
      GRANT ALL PRIVILEGES ON lab3.* TO 'mnhs_user'@'localhost';
      
      FLUSH PRIVILEGES;


Import the schema from `../Project.sql` into the `lab3` database before running the app.

Running the App (from `MNHS_APP`):

      python3  app.py



