# 1/29/2026
Potential Plan A for Deployment on GCP: Cloud Run + Cloud SQL (Not implemented yet):
  - Create a Cloud SQL (MySQL) instance + database (e.g. paw_match) + user, then run backend/db/schema.sql (and optionally backend/db/  
    seed.sql) against that DB                                                           
  - Deploy the service from backend/ to Cloud Run, and attach the Cloud SQL instance so the /cloudsql/... Unix socket exists
  - Set DATABASE_URL to use the Cloud SQL socket (note localhost, not 127.0.0.1):                                                       
      - mysql://USER:PASSWORD@localhost:3306/paw_match?socketPath=/cloudsql/PROJECT:REGION:INSTANCE                                     
  - Ensure the Cloud Run runtime service account has the Cloud SQL Client IAM role
  - Hit the deployed URL’s /health endpoint to verify DB connectivity