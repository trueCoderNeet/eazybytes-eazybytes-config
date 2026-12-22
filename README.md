# Microservices Configuration Repository

Centralized configuration repository storing `application.yaml` files for all microservices. Designed to work seamlessly with **Spring Cloud Config Server** (or similar externalized configuration management systems).

---

## 📁 Repository Structure

Configurations are organized by service name and environment profile. Shared defaults live at the root level.

```text
.
├── application.yaml                 # Global defaults shared across all services & profiles
├── application-dev.yaml             # Global overrides for Dev
├── application-prod.yaml            # Global overrides for Prod
├── order-service/
│   ├── order-service.yaml           # Default config for order-service
│   ├── order-service-dev.yaml       # Dev overrides for order-service
│   ├── order-service-qa.yaml        # QA overrides for order-service
│   └── order-service-prod.yaml      # Prod overrides for order-service
├── payment-service/
│   ├── payment-service.yaml
│   └── payment-service-prod.yaml
└── README.md

Naming Convention: {spring.application.name}-{spring.profiles.active}.yaml

🔄 Configuration Precedence

Properties are loaded in the following order (most specific wins):

{service-name}-{profile}.yaml
{service-name}.yaml
application-{profile}.yaml
application.yaml
🌍 Environments & Profiles
Profile	Description	Branch / Tag Strategy
default	Base configuration shared across all environments	main
dev	Local and development environments	main / develop
qa	Automated testing and QA environments	main / release tags
prod	Production environment (requires PR approval)	Protected main / release tags
🔐 Security & Secrets Management

Never commit plaintext secrets (passwords, API keys, tokens, or certificates) to this repository.

External Secret Stores: Reference secrets via environment variables, AWS Secrets Manager, HashiCorp Vault, or Kubernetes Secrets.
Encrypted Properties: If using Spring Cloud Config encryption, store values with the {cipher} prefix:
spring:
Copy path
datasource:
Copy path
password: {cipher}AQA8x7...encrypted_value...
Copy path
🛠️ Making Changes
Create a branch from main (e.g., config/order-service-timeout).
Update or add the relevant YAML file(s).
Validate YAML syntax locally before committing to avoid breaking Config Server parsing.
Open a Pull Request with a clear description of the change and the affected services/environments.
Refresh running services (if dynamic refresh is enabled):
Single instance: POST /actuator/refresh
Broadcast via Spring Cloud Bus: POST /actuator/busrefresh
🧪 Verifying Config Resolution

Once merged, verify how the Config Server resolves properties for a specific service and profile:

curl -X GET http://<config-server-host>:<port>/<service-name>/<profile>

Example:

curl -X GET http://localhost:8888/order-service/dev
<ElicitationsGroup message="Want to harden or customize this config repo?">
  <Elicitation label="Add a GitHub Actions workflow to validate YAML syntax" query="Create a GitHub Actions workflow that validates all YAML files and checks for accidentally committed secrets on every pull request."/>
  <Elicitation label="Generate a starter application.yaml template for microservices" query="Generate a production-ready shared application.yaml template for Spring Boot microservices covering logging, actuator, and timeouts."/>
  <Elicitation label="Show how to set up Spring Cloud Config Server with this repo" query="Show how to configure a Spring Cloud Config Server to connect to this Git repository with search paths for service folders."/>
</ElicitationsGroup>
