# Lab AWS CLI

Automatización e interacción básica con AWS CLI usando Bash.

## Scripts

| Script | Descripción |
|--------|-------------|
| `check_aws.sh` | Verifica instalación y autenticación de AWS CLI |
| `listar_recursos_aws.sh` | Lista buckets S3, usuarios y roles IAM |
| `subir_archivo_s3.sh` | Sube un archivo local a un bucket S3 |

## Uso

```bash
chmod +x *.sh
./check_aws.sh
./listar_recursos_aws.sh
./subir_archivo_s3.sh archivo.txt <nombre-bucket>
```
