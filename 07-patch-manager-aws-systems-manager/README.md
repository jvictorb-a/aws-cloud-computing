# 🛡️ Reforço da segurança de sistemas com o Patch Manager via AWS Systems Manager

## 🎯 Objetivos
- Aplicar patches de atualização em instâncias Linux utilizando a linha de base (*baseline*) padrão da AWS.
- Criar uma linha de base de patches personalizada para servidores Windows.
- Utilizar grupos de patches (*Patch Groups*) e etiquetas (*tags*) do Amazon EC2 para segmentar e aplicar atualizações em instâncias Windows.
- Verificar e validar a conformidade (*Compliance*) dos patches aplicados em todo o ambiente gerido.

---

## 📋 Cenário proposto
Em ambientes corporativos com dezenas ou milhares de servidores, manter sistemas operacionais e aplicações atualizados manualmente é complexo e arriscado. Neste laboratório, utilizamos o **Patch Manager** do **AWS Systems Manager** em uma frota composta por **6 instâncias EC2** (3 instâncias Linux e 3 instâncias Windows), garantindo a aplicação de atualizações de segurança e o acompanhamento da conformidade de forma centralizada, sem necessidade de acesso individual via SSH ou RDP.

---

## 🚀 Etapas executadas, resumo de estudo e evidências

### 1. Inventário e aplicação de patches no Linux (linha de base padrão)

- **O que foi feito:** Verificamos as 6 instâncias gerenciadas no **Gerenciador de frotas** (*Fleet Manager*), inspecionamos os detalhes da instância `Linux-1` (incluindo a função IAM associada) e executamos **Aplicar patch agora** (*Patch now*) com *Verificar e instalar* (*Scan and install*) e *Reiniciar se necessário* (*Reboot if needed*) para as instâncias Linux marcadas com `Patch Group = LinuxProd`.
- **Conceito-chave para estudo:** O **Fleet Manager** centraliza a visualização e administração de nós gerenciados pelo Systems Manager, exigindo o **SSM Agent** ativo e permissões adequadas via **IAM Role** (como `AmazonSSMManagedInstanceCore`). Já o **Patch Manager** utiliza *baselines* padrão mantidas pela AWS para aplicar correções de forma automatizada.
- **Por que importa:** Elimina a necessidade de abrir portas SSH/RDP ou acessar servidor por servidor para auditar e atualizar a frota.

![Gerenciador de frotas](./evidencias/01-fleet-manager-instancias.png)

![Patch Linux concluído](./evidencias/02-patch-linux-concluido.png)

---

### 2. Criação de linha de base personalizada (Windows)

- **O que foi feito:** Criamos a linha de base personalizada `WindowsServerSecurityUpdates` para **WindowsServer2019** em **Listas de referência de patches**, definindo regras de aprovação automática (*Auto-approval* de 3 dias) para atualizações de segurança (`SecurityUpdates`) nas severidades **Critical** e **Important**, e vinculamos o grupo `WindowsProd`.
- **Conceito-chave para estudo:** Uma *patch baseline* define quais patches são aprovados ou rejeitados, a janela de aprovação automática (em dias) e o nível de severidade reportado na conformidade. Cada *Patch Group* só pode apontar para uma baseline por sistema operacional.
- **Por que importa:** Dá governança e controle fino sobre o ciclo de atualização em ambientes críticos, evitando instalar patches sem validação prévia e padronizando critérios de risco.

![Baseline Windows criada](./evidencias/03-baseline-windows-criada.png)

---

### 3. Etiquetagem e aplicação de patches nas instâncias Windows

- **O que foi feito:** Adicionamos a etiqueta `Patch Group = WindowsProd` nas instâncias `Windows-1`, `Windows-2` e `Windows-3` no **Amazon EC2**, disparamos a operação no **Patch Manager** para `tag:Patch Group: WindowsProd` e acompanhamos o **ID de execução** e a **Saída** (*Output*) no **Comando de execução** (*Run Command*), validando a etapa `PatchWindows`.
- **Conceito-chave para estudo:** As **tags** do EC2 funcionam como seletores dinâmicos de destino, enquanto os **Patch Groups** conectam as instâncias à *baseline* correta. Por baixo dos panos, o Patch Manager orquestra execuções via **State Manager** e **Run Command** (documento `PatchBaselineOperations`).
- **Por que importa:** Permite escalar atualizações para grupos específicos de servidores (como produção, homologação ou banco de dados) sem alterar scripts manualmente a cada nova máquina criada.

![Tags instâncias Windows](./evidencias/04-tags-instancias-windows.png)

![Run Command Output Windows](./evidencias/05-run-command-output-windows.png)

---

### 4. Verificação de conformidade

- **O que foi feito:** Acompanhamos o **Painel** e a aba **Relatórios de conformidade** do **Gerenciador de patches** para verificar o status de conformidade das instâncias após a aplicação das atualizações e eventuais reinicializações.
- **Conceito-chave para estudo:** O relatório de conformidade consolida o estado de cada nó gerenciado (em conformidade ou não conforme com base nas regras da *baseline* aplicada), permitindo identificar patches ausentes, falhas ou reinicializações pendentes.
- **Por que importa:** Garante auditoria contínua e visibilidade gerencial/técnica sobre a saúde de segurança da infraestrutura na nuvem.

![Compliance Reporting Final](./evidencias/06-compliance-reporting-final.png)

---

## 🧠 Análise técnica e conclusões
- **Segmentação segura com Grupos de patches e Tags:** Associar grupos de patches a etiquetas do EC2 evita que atualizações sejam aplicadas em grupos incorretos de servidores e facilita a padronização de ambientes.
- **Equilíbrio entre padrão e personalização:** Linhas de base padrão aceleram a manutenção em sistemas como o Linux, enquanto linhas de base personalizadas permitem controlar critérios específicos de severidade, classificação e janela de aprovação no Windows.
- **Rastreabilidade operacional:** A integração entre **Gerenciador de patches**, **Gerenciador de estados** e **Comando de execução** permite acompanhar o progresso e inspecionar os registros detalhados de cada etapa executada.
