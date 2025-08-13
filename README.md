# WordPress on Kubernetes with Helm

A production-ready Helm chart for deploying WordPress with MySQL on Kubernetes, featuring persistent storage, ingress configuration, and enterprise-grade best practices.

## 🚀 Features

- **WordPress** with persistent file storage
- **MySQL 8.0** with persistent database storage  
- **Nginx Ingress** with custom domain support
- **Resource management** with requests and limits
- **Health checks** and readiness probes
- **Security contexts** and proper RBAC
- **Flexible storage classes** and node scheduling
- **Production-ready** configurations

## 📋 Prerequisites

- Kubernetes cluster (1.19+)
- Helm 3.x
- Nginx Ingress Controller
- Storage provisioner (for PVCs)

## 🛠️ Installation

### Quick Start

```bash
# Clone the repository
git clone <your-repo-url>
cd Wordpress-k8

# Install with default values
helm install my-wordpress wordpress-helm/

# Check deployment status
kubectl get pods
kubectl get ingress
```

### Custom Installation

```bash
# Install with custom values
helm install wordpress-prod wordpress-helm/ \
  --set mysql.persistence.size=20Gi \
  --set wordpress.persistence.size=10Gi \
  --set ingress.hosts[0].host=mysite.example.com
```

### Using Values File

```bash
# Create custom values
cat > custom-values.yaml <<EOF
mysql:
  auth:
    rootPassword: "secure-root-password"
    password: "secure-wp-password"
  persistence:
    size: 20Gi

wordpress:
  persistence:
    size: 10Gi

ingress:
  hosts:
    - host: mysite.example.com
      paths:
        - path: /
          pathType: Prefix
EOF

# Install with custom values
helm install wordpress-prod wordpress-helm/ -f custom-values.yaml
```

### Password Encoding

Passwords in values.yaml are automatically base64 encoded by the chart. You can also pre-encode them:

```bash
# Encode passwords manually
echo -n "your-password" | base64
# Output: eW91ci1wYXNzd29yZA==

# Use in values.yaml (optional - chart handles encoding automatically)
mysql:
  auth:
    rootPassword: "your-plain-password"  # Chart will encode this
    # OR use pre-encoded
    rootPassword: "eW91ci1wYXNzd29yZA=="  # Pre-encoded password
```

## ⚙️ Configuration

### Key Configuration Options

| Parameter | Description | Default |
|-----------|-------------|---------|
| `mysql.auth.rootPassword` | MySQL root password | `rootpassword` |
| `mysql.auth.password` | WordPress database password | `wordpresspass` |
| `mysql.persistence.size` | MySQL storage size | `10Gi` |
| `wordpress.persistence.size` | WordPress storage size | `5Gi` |
| `ingress.hosts[0].host` | Domain name | `project.kbefkbef.online` |
| `mysql.resources.limits.memory` | MySQL memory limit | `512Mi` |
| `wordpress.resources.limits.memory` | WordPress memory limit | `256Mi` |

### Storage Classes

```yaml
# Use specific storage class
global:
  storageClass: "fast-ssd"

# Or per component
mysql:
  persistence:
    storageClass: "database-storage"
wordpress:
  persistence:
    storageClass: "web-storage"
```

## 🔧 Management

### Upgrade Deployment

```bash
helm upgrade my-wordpress wordpress-helm/
```

### Scale WordPress

```bash
helm upgrade my-wordpress wordpress-helm/ --set wordpress.replicas=3
```

### Backup Database

```bash
kubectl exec -it deployment/my-wordpress-mysql -- mysqldump -u root -p wordpress > backup.sql
```

### Uninstall

```bash
helm uninstall my-wordpress
```

## 🌐 Access Your Site

After deployment, access WordPress at your configured domain or use port-forwarding:

```bash
# Port forward for local access
kubectl port-forward service/my-wordpress-wordpress 8080:80

# Visit http://localhost:8080
```

## 📁 Project Structure

```
wordpress-helm/
├── Chart.yaml              # Chart metadata
├── values.yaml             # Default configuration
├── templates/
│   ├── _helpers.tpl        # Template helpers
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── mysql-pvc.yaml
│   ├── wordpress-deployment.yaml
│   ├── wordpress-service.yaml
│   ├── wordpress-pvc.yaml
│   ├── secrets.yaml
│   ├── ingress.yaml
│   └── NOTES.txt          # Post-install instructions
└── README.md
```

## 🔒 Security Features

- Non-root container execution
- Resource limits and requests
- Health checks and readiness probes
- Kubernetes secrets for sensitive data
- Security contexts with proper user/group IDs

## 🚨 Troubleshooting

### Common Issues

**Database Connection Error:**
```bash
# Check MySQL pod logs
kubectl logs deployment/my-wordpress-mysql

# Verify secrets
kubectl get secrets my-wordpress-mysql -o yaml
```

**Storage Issues:**
```bash
# Check PVC status
kubectl get pvc

# Describe PVC for events
kubectl describe pvc my-wordpress-mysql
```

**Ingress Not Working:**
```bash
# Check ingress status
kubectl get ingress
kubectl describe ingress my-wordpress-wordpress-ingress
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test the deployment
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- WordPress community for the excellent CMS
- MySQL team for the robust database
- Kubernetes and Helm communities for the orchestration tools