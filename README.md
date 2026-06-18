## Backend Architecture Designing

Based on my understanding of the LocalEats application requirements, I designed the backend structure by dividing the application into independent feature modules such as users, restaurants, menu, orders, payments, and notifications.

Each module is organized based on its own responsibilities, where API routes handle requests, service layers manage business logic, repositories handle database interactions, models represent database entities, and schemas define data validation.

I separated common functionalities like database connection, authentication, configuration, exception handling, and logging into a core module since they are shared across multiple features.

I also included API versioning to keep the application scalable for future changes, along with testing, migration, and deployment-related folders to support a production-ready workflow. 

.env File is where we create a virtual enviroment instead of loading the libraries on local environment so we create,activate and install every libraries needed for for app which is listed under requirements.txt
