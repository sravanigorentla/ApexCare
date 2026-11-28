# ApexCare Deployment Guide on Render

## Architecture Overview
ApexCare consists of 6 Spring Boot microservices and PostgreSQL:
1. **apexcare-postgres** (Render Managed PostgreSQL Database)
2. **apexcare-eureka** (Netflix Eureka Service Registry - Port 8761)
3. **apexcare-gateway** (Spring Cloud API Gateway - Port 8085)
4. **apexcare-auth** (Authentication & JWT Service - Port 8081)
5. **apexcare-patient** (Patient & EHR Service - Port 8082)
6. **apexcare-appointment** (Appointments & Emergency Triage - Port 8083)
7. **apexcare-billing** (Invoices & Payments - Port 8084)

---

## 1-Click Deployment Using Render Blueprint

1. **Sign in to Render**: Go to [https://dashboard.render.com](https://dashboard.render.com).
2. Click **New +** in the top right corner and select **Blueprint**.
3. Connect your GitHub repository: `https://github.com/sravanigorentla/ApexCare`.
4. Render will automatically detect `render.yaml` in the root directory.
5. Review the resources to be created (PostgreSQL database + 6 Web Services).
6. Click **Apply**.
7. Render will build and deploy:
   - First, PostgreSQL database will be provisioned.
   - Then, Eureka server will build and start.
   - Subsequently, Auth, Patient, Appointment, Billing services and API Gateway will build and connect.

---

## Accessing the API Gateway
Once deployed, the `apexcare-gateway` will provide a public HTTPS URL:
`https://apexcare-gateway-xtv9.onrender.com`

All endpoints are accessible through this gateway:
- **Authentication**: `https://apexcare-gateway-xtv9.onrender.com/api/auth/**`
- **Patients**: `https://apexcare-gateway-xtv9.onrender.com/api/patients/**`
- **Appointments**: `https://apexcare-gateway-xtv9.onrender.com/api/appointments/**`
- **Billing**: `https://apexcare-gateway-xtv9.onrender.com/api/billing/**`
- **Health Check**: `https://apexcare-gateway-xtv9.onrender.com/actuator/health`

---

## Notes on Free Tier
- Render Free Tier provides 512MB RAM per web service.
- Each service is configured with `-Xmx256m -Xms128m` JVM flags for optimal memory performance.
- Free web services spin down after 15 minutes of inactivity and wake up upon incoming requests.
