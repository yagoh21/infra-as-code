<img width="1344" height="756" alt="5a9db056-74bd-4d36-a11b-b9747de382dd" src="https://github.com/user-attachments/assets/39833638-162c-4a79-a48c-3530eec5332f" />

# Infra as Code (AWS + Terraform)

Repositório de Infraestrutura como Código (IaC) utilizando **Terraform** para provisionar e gerenciar recursos na **AWS** de forma padronizada, versionada e automatizada via **GitHub Actions**.

## Estrutura do Projeto

```text
infra-as-code/
├── .github/          # Workflows de CI/CD (GitHub Actions)
├── backend.tf        # Configuração do backend remoto (armazenamento do state)
├── ec2.tf            # Provisionamento de instância(s) EC2
├── ecr.tf            # Criação de repositório(s) de imagens Docker (Amazon ECR)
├── provider.tf       # Configuração do provedor AWS
└── README.md         # Documentação do projeto

Recursos Provisionados
Backend Remoto (backend.tf): gerenciamento seguro do arquivo terraform.tfstate (ex.: Amazon S3).

Computação (ec2.tf): instância(s) EC2 na AWS (<tipo-da-instancia> na região <regiao-aws>).

Container Registry (ecr.tf): repositório Amazon ECR para armazenamento de imagens Docker.

Provider (provider.tf): configuração de integração e região padrão da AWS.

Pré-requisitos
Antes de executar o projeto localmente, você precisa ter instalado e configurado:

Terraform (versão >= <versao>)

AWS CLI configurado com credenciais válidas (aws configure)

Permissões IAM necessárias para criar/gerenciar recursos de S3, EC2 e ECR

Como Utilizar Localmente
Clone o repositório:

git clone [https://github.com/yagoh21/infra-as-code.git](https://github.com/yagoh21/infra-as-code.git)
cd infra-as-code

Inicialize o Terraform (baixa os providers e conecta ao backend remoto):
terraform init

Valide a sintaxe dos arquivos:
terraform validate

Visualize o plano de execução:
terraform plan

Aplique as alterações na infraestrutura:
terraform apply

Atenção: Para destruir os recursos criados e evitar custos desnecessários, execute terraform destroy.

Automação (CI/CD)
Este repositório utiliza GitHub Actions (pasta .github/) para automatizar o fluxo do Terraform.

Secrets necessários no GitHub (Settings > Secrets and variables > Actions):

AWS_ACCESS_KEY_ID

AWS_SECRET_ACCESS_KEY

AWS_REGION (se utilizado no workflow)

![Arquitetura do Projeto](docs/arquitetura.png)
