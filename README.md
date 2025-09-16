# resume-sto-az900
Resumo das lições aprendidas no laboratório de Armazenamento no Azure do bootcamp "Microsoft Azure AZ-900" na DIO

---

## Introdução
Este repositório contém anotações e práticas relacionadas a **Contas de armazenamento do Azure** e seus recursos. O objetivo é compreender os principais tipos de redundância, serviços de arquivos, camadas de acesso e opções de migração.

---

## Resumo do Aprendizado

### Redundância de Armazenamento
- **LRS (Locally Redundant Storage)**: replica os dados em um datacenter individual (uso preferencial em ambiente de **testes**).
    - Durabilidade: 11 noves
- **ZRS (Zone-Redundant Storage)**: replica em três datacenters (zonas de disponibilidade).
    - Durabilidade: 12 noves
- **GRS (Geo-Redundant Storage)**: replica entre região primária e secundária, cada uma com um datacenter, garantindo recuperação de desastre.
    - Durabilidade: 16 noves
- **GZRS (Geo-Zone-Redundant Storage)**: combina redundância de zona + replicação geográfica.
    - Durabilidade: 16 noves

### Serviços de Armazenamento
- **Blob Storage**: dados não estruturados (imagens, vídeos, documentos).  
- **Disk Storage**: discos para VMs.  
- **File Storage**: compartilhamentos de arquivos com protocolo SMB.  
- **Queue Storage**: mensagens assíncronas entre aplicações.  
- **Table Storage**: dados NoSQL estruturados.  

### Pontos de Extremidade
- **Blob**: `*.blob.core.windows.net`  
- **Data Lake Gen2**: `*.dfs.core.windows.net`  
- **Arquivos**: `*.file.core.windows.net`  
- **Filas**: `*.queue.core.windows.net`  
- **Tabelas**: `*.table.core.windows.net`  

### Camadas de Acesso
- **Hot**: dados acessados frequentemente.  
- **Cool**: acessados esporadicamente.  
- **Cold**: raramente acessados.  
- **Archive**: armazenamento de longo prazo, menor custo.  

### Migrações e Gerenciamento
- **Data Box**: dispositivo físico para migração de grandes volumes (40 a 80 TB).  
- **AzCopy**: ferramenta de linha de comando para transferências unidirecionais.  
- **Storage Explorer**: interface gráfica para gerenciar contas de armazenamento.  
- **File Sync**: sincronização bidirecional entre servidores locais e Azure Files.  

---

## 📝 Boas Práticas e Lembretes
- O **nome da Storage Account** deve ser único (exclusivo), de 3 a 24 caracteres, apenas letras minúsculas e números.  
- **Redundância Premium** cobra toda a alocação, mesmo se não usar tudo.  
- **File Share** usa **SMB (porta 445)** – verificar se a rede/firewall permite.  
- Sempre revisar a camada de acesso adequada ao perfil de uso para **otimizar custos**.  
