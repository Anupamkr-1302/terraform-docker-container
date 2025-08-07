# 🚀 Terraform Docker Container Provisioning

This project is part of a DevOps internship task focused on provisioning Docker containers using Terraform (Infrastructure as Code).

## 📌 Objective

Provision a Docker container (Nginx) using Terraform on a local machine.

---

## 🛠 Tools Used

- Terraform v1.x
- Docker Engine
- Provider: `kreuzwerker/docker`

---

## 🧱 Project Structure

```
terraform-docker-container/
├── main.tf           # Terraform configuration for Docker image & container
├── terraform.log     # Captured execution logs (init, plan, apply, destroy)
└── README.md         # Project explanation and setup
```

---

## ✅ Steps Performed

1. **Wrote Terraform configuration** to:
   - Pull `nginx:latest` Docker image
   - Create and run a container on port 8080

2. **Executed Terraform commands**:
   ```bash
   terraform init
   terraform plan
   terraform apply -auto-approve
   ```

3. **Verified running container** using:
   ```bash
   docker ps
   ```

4. **Destroyed infrastructure** using:
   ```bash
   terraform destroy -auto-approve
   ```

---

## ⚠️ Troubleshooting Notes

- Encountered a port conflict on `8080`, due to Jenkins running.
- Verified with:
  ```bash
  sudo lsof -i :8080
  ```
- Resolved by either stopping Jenkins or updating container port.

---

## 📷 Optional

You can access the Nginx container in your browser at:
```
http://localhost:8080
```

---

## 📁 Execution Log

All terminal output was logged and saved in `terraform.log`.

---

## 📎 Submission

- [x] `main.tf`
- [x] `terraform.log`
- [x] `README.md`
