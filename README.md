# Laboratório AWS — Storage Gateway (S3 File Gateway) com NFS e SMB

Projeto de aprendizado prático de **armazenamento híbrido** com **AWS Storage Gateway (S3 File Gateway)**. O laboratório mostra como disponibilizar dados locais na nuvem usando protocolos de arquivo conhecidos (NFS/SMB), com o gateway fazendo a ponte entre hosts on-premises (simulados em EC2) e buckets no **Amazon S3**, incluindo monitoramento pelo **Amazon CloudWatch**.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, IP real, ID de conta ou identificador sensível é publicado aqui.

## Objetivos

- Implantar e ativar um appliance do **S3 File Gateway** (instância EC2).
- Entender as portas de rede necessárias para ativação e para tráfego NFS/SMB.
- Criar buckets S3 para back-end dos compartilhamentos.
- Criar um compartilhamento **NFS**, montar em instâncias Linux, copiar dados e validar acesso a partir de outro host.
- Criar um compartilhamento **SMB**, montar em instâncias Windows, copiar dados e validar acesso a partir de outro host.
- Acompanhar métricas do gateway no **Amazon CloudWatch**.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **AWS Storage Gateway (S3 File Gateway)** | Appliance virtual que expõe NFS/SMB e armazena objetos no S3 |
| **Armazenamento híbrido** | Acesso local (baixa latência via cache) com persistência no S3 |
| **Amazon S3** | Buckets como destino dos compartilhamentos de arquivos |
| **NFS (v4.1)** | Compartilhamento de arquivos para hosts Linux (montagem e cópia) |
| **SMB (v3)** | Compartilhamento de arquivos para hosts Windows (mapeamento de unidade) |
| **Security Groups / portas** | Liberação controlada (ativação, NFS 2049/111, SMB 445, 443 ao serviço) |
| **Amazon CloudWatch** | Métricas de bytes transferidos e saúde/uso do cache |

## Cenário

Uma organização quer manter o acesso a arquivos no padrão de rede local (NFS/SMB), mas armazenar os dados de forma durável e escalável no S3. O S3 File Gateway recebe leituras/escritas dos hosts, mantém cache local para os dados mais usados e sincroniza objetos com o bucket S3.

## Arquitetura

![Arquitetura do S3 File Gateway com NFS/SMB e Amazon S3](images/arquitetura-storage-gateway-s3-file.svg)

Fluxo resumido:

- O **S3 File Gateway** é implantado como instância EC2 (com disco de cache) e ativado no serviço.
- Hosts **Linux** montam o compartilhamento **NFS**; hosts **Windows** mapeiam o compartilhamento **SMB**.
- O gateway traduz operações de arquivo em objetos no **S3** (um bucket por compartilhamento).
- O tráfego é controlado por **Security Groups** (apenas portas necessárias).
- Métricas de operação e cache são observadas no **CloudWatch**.

## Portas de rede (referência do lab)

| Uso | Porta/Protocolo |
|---|---|
| Ativação do gateway (HTTP) | 80/TCP (pode ser removida após ativar) |
| Comunicação do gateway com AWS | 443/TCP (saída) |
| NFS (montagem/dados) | 2049/TCP (e 111/TCP conforme necessidade) |
| SMB | 445/TCP |

> Em produção, restrinja a origem às sub-redes/hosts necessários e prefira integração com AD para SMB.

## Passo a passo (resumo da prática)

### 1) Buckets S3

1. Criar um bucket para o compartilhamento NFS (nome globalmente único).
2. Criar um bucket para o compartilhamento SMB.
3. Manter configurações padrão do lab.

### 2) Implantar e ativar o S3 File Gateway

1. No console do Storage Gateway, criar gateway do tipo **Amazon S3 File Gateway**.
2. Lançar a instância EC2 do appliance (AMI do gateway), definir VPC/sub-rede, IP público (conforme lab) e security group.
3. Anexar um volume EBS adicional para **cache**.
4. Ativar o gateway informando o IP/endereço do appliance e endpoint público.
5. Alocar o disco local como **Cache** e concluir a configuração.

### 3) Compartilhamento NFS (Linux)

1. Criar file share NFS apontando para o bucket NFS e para a role IAM do gateway.
2. Ajustar *Allowed clients* (CIDRs das sub-redes dos hosts).
3. No security group do gateway, permitir NFS (2049/111) a partir da sub-rede dos hosts Linux.
4. Na instância Linux: criar ponto de montagem, montar o share (`mount -t nfs -o nolock,hard ...`) e copiar arquivos de teste.
5. Confirmar os objetos no bucket S3.
6. Montar o mesmo share em outra instância Linux e validar leitura/remoção refletindo no bucket.

### 4) Compartilhamento SMB (Windows)

1. Definir autenticação de convidado SMB (ou AD em produção) no gateway.
2. Criar file share SMB apontando para o bucket SMB.
3. No security group, permitir SMB (445) a partir da sub-rede dos hosts Windows.
4. Na instância Windows: mapear a unidade (`net use ...`) e copiar arquivos.
5. Confirmar os objetos no bucket S3 e validar acesso a partir de outro host Windows.

### 5) Monitoramento (CloudWatch)

1. Abrir as métricas do gateway no CloudWatch.
2. Observar exemplos: `CloudBytesUploaded/Downloaded`, `CacheHitPercent`, `CachePercentUsed`, `CachePercentDirty`.
3. Interpretar: cache hit alto indica leituras atendidas localmente; uso de cache muito alto pode exigir ajuste.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Gateway | Status **Running/Em execução** após ativação e alocação de cache |
| Buckets S3 | Objetos aparecem após cópia pelos shares |
| NFS | Montagem bem-sucedida em Linux; dados visíveis em outro host |
| SMB | Unidade mapeada no Windows; dados visíveis em outro host |
| Security Group | Apenas portas necessárias liberadas para origens corretas |
| CloudWatch | Métricas de bytes/cache disponíveis para o gateway |

## Boas práticas

- Abrir somente as portas necessárias e limitar a origem (CIDR/SG) ao mínimo.
- Remover regra de ativação (80) após concluir a ativação.
- Usar IAM role com menor privilégio para o gateway acessar o bucket.
- Em produção, integrar SMB ao Active Directory e evitar acesso de convidado.
- Dimensionar o disco de cache conforme o conjunto de trabalho (working set).
- Habilitar logs/monitoramento (CloudWatch) e revisar custos/ lifecycle no S3.

## Limpeza

Em conta própria (em lab gerenciado os recursos podem ser removidos automaticamente):

1. Remover compartilhamentos de arquivos (NFS/SMB) no Storage Gateway.
2. Excluir o gateway.
3. Esvaziar e excluir os buckets S3.
4. Encerrar instâncias EC2 e remover volumes/recursos criados para o teste.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-storage-gateway-s3-file.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referências conceituais consultadas: documentação oficial da AWS (AWS Storage Gateway / S3 File Gateway, Amazon S3 e Amazon CloudWatch), disponível em https://docs.aws.amazon.com/storagegateway/.

---

**Data da atividade:** 29 de outubro de 2026.
