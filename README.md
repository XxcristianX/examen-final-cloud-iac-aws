# Examen Final — Cloud Computing (UFPSO)
## Infraestructura como Código (IaC) y Automatización en AWS con CloudFormation y GitHub Actions

**Escenario:** Migración de infraestructura manual a un modelo 100 % automatizado con Infraestructura como Código para **CloudComputing Electiva S.A.**  
**Universidad:** Universidad Francisco de Paula Santander Ocaña (UFPSO) — Ingeniería de Sistemas (10.º Semestre)  
**Asignatura:** Cloud Computing  
**Docente:** Ing. Wilder Andrés Duarte Neira  
**Región AWS:** `us-east-1` (Norte de Virginia)

---

## Integrantes y División de Responsabilidades

| Rol | Estudiante | Código | Alcance Asignado |
| :--- | :--- | :---: | :--- |
| **Integrante 1** | Cristian Eduardo Peñaloza Granados | `0191986` | Stacks 1 (`s3.yml`), 2 (`iam.yml`), 3 (`security.yml`), aplicación web (`app/`) y workflow de despliegue (`.github/workflows/deploy.yml`). |
| **Integrante 2** | Jhonatan David Quiroga Pérez | `0191957` | Stacks 4 (`ec2.yml`), 5 (`alb-asg.yml`), 6 (`automation.yml`) y workflow de destrucción (`.github/workflows/destroy.yml`). |

---

## Estructura del Repositorio

```text
examen-final-cloud-iac-aws/
├── .github/
│   └── workflows/
│       ├── deploy.yml              # [Integrante 1] Despliegue ordenado (Stacks 1 -> 6)
│       └── destroy.yml             # [Integrante 2] Destrucción ordenada (Stacks 6 -> 1)
├── app/
│   ├── index.html                  # [Integrante 1] Aplicación web corporativa
│   └── status.html                 # [Integrante 1] Página de verificación de estado/health check
├── templates/
│   ├── s3.yml                      # [Integrante 1] Stack 1 - S3 Storage privado
│   ├── iam.yml                     # [Integrante 1] Stack 2 - IAM Security (mínimo privilegio)
│   ├── security.yml                # [Integrante 1] Stack 3 - Security Groups (EC2 y ALB)
│   ├── ec2.yml                     # [Integrante 2] Stack 4 - EC2 Estática + Elastic IP + S3 + Logs
│   ├── alb-asg.yml                 # [Integrante 2] Stack 5 - ALB + TG + Launch Template + ASG + Warm Pool
│   └── automation.yml              # [Integrante 2] Stack 6 - Scheduled Actions + LT v2 + Update ASG
└── README.md
```

---

## Nomenclatura de Stacks y Contrato de Exports (CloudFormation)

Para garantizar el acoplamiento limpio entre los stacks de ambos integrantes mediante `Fn::ImportValue`, se establece el prefijo estándar de exportación: **`CloudFinal-0191986`**.

| Orden | Stack Name en AWS | Archivo | Integrante | Exports Publicados (`Fn::ImportValue`) |
| :---: | :--- | :--- | :---: | :--- |
| **1** | `S3-0191986-Cristian-Penaloza` | `templates/s3.yml` | 1 | `CloudFinal-0191986-S3BucketName`<br>`CloudFinal-0191986-S3BucketArn` |
| **2** | `IAM-0191986-Cristian-Penaloza` | `templates/iam.yml` | 1 | `CloudFinal-0191986-IamPolicyArn`<br>`CloudFinal-0191986-IamRoleName`<br>`CloudFinal-0191986-IamRoleArn`<br>`CloudFinal-0191986-InstanceProfileName`<br>`CloudFinal-0191986-InstanceProfileArn` |
| **3** | `SecurityGroups-0191986-Cristian-Penaloza` | `templates/security.yml` | 1 | `CloudFinal-0191986-VpcId`<br>`CloudFinal-0191986-AlbSecurityGroupId`<br>`CloudFinal-0191986-Ec2SecurityGroupId`<br>`CloudFinal-0191986-AsgSecurityGroupId` |
| **4** | `EC2-0191957-Jhonatan-Quiroga` | `templates/ec2.yml` | 2 | `CloudFinal-0191957-Ec2InstanceId`<br>`CloudFinal-0191957-Ec2ElasticIp` |
| **5** | `ALB-ASG-0191957-Jhonatan-Quiroga` | `templates/alb-asg.yml` | 2 | `CloudFinal-0191957-AlbDnsName`<br>`CloudFinal-0191957-LaunchTemplateId`<br>`CloudFinal-0191957-AutoScalingGroupName` |
| **6** | `Automation-0191957-Jhonatan-Quiroga` | `templates/automation.yml` | 2 | Outputs de Scheduled Actions y versión 2 del Launch Template |

> **Nota de compatibilidad AWS Free Tier (`us-east-1`):** Utilizar tipo de instancia **`t3.micro`** en los Stacks 4 y 5.

---

## Estructura del Bucket S3 (Stack 1)

El bucket S3 se aprovisiona completamente **privado** (bloqueo total de acceso público) con la siguiente jerarquía de prefijos:

- `app/` — Archivo comprimido `app.zip` con el código del proyecto web.
- `logs/deploy/` — Registros de despliegue generados desde la instancia EC2.
- `logs/debug/` — Registros de depuración y diagnóstico (Instance ID, fecha, IP privada/pública).

---

## Estrategia GitFlow y Reglas de Protección

1. **`main`**: Rama de producción protegida. Única rama autorizada para ejecutar despliegues hacia AWS desde GitHub Actions.
2. **`develop`**: Rama de integración protegida. Recibe los aportes de ambos integrantes mediante Pull Requests.
3. **`feature/*`**: Ramas de trabajo por componente (ej. `feature/stack1-s3`, `feature/stack2-iam`, `feature/stack3-security`, `feature/workflow-deploy`, `feature/stack4-ec2`, etc.).
4. **Reglas obligatorias en `main` y `develop`**:
   - Prohibición de push directo.
   - Integración exclusiva vía Pull Request.
   - Mínimo una (1) aprobación obligatoria del otro integrante.
   - Bloqueo de auto-aprobación del autor del PR.
   - Descarte automático de aprobaciones obsoletas ante nuevos commits.
