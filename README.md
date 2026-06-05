<h1 align="center">🏥 CentralTI</h1>

<p align="center">
  <b>Plataforma unificada de inventário e monitoramento de TI hospitalar.</b><br>
  Um só aplicativo para cadastrar, monitorar ao vivo e dar suporte às máquinas e impressoras de um hospital.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/plataforma-Windows-0078D6?logo=windows" alt="Windows">
  <img src="https://img.shields.io/badge/stack-Electron%20%2B%20Node.js-47848F?logo=electron" alt="Electron">
  <img src="https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-success" alt="Status">
  <img src="https://img.shields.io/badge/licen%C3%A7a-propriet%C3%A1ria-red" alt="Licença proprietária">
</p>

> **Vitrine do projeto.** Este repositório mostra o produto (telas e recursos).
> O **código-fonte é fechado** e mantido em repositório privado — veja [Licença](#-licença).

---

## 💡 O que é

O **CentralTI** junta, num app só, as duas metades da gestão de TI de um hospital:
o **inventário** de máquinas, impressoras e toners, e o **monitoramento ao vivo**
das máquinas (status, telemetria, tela remota e ações). Tudo a partir de um
**cadastro único** — a mesma máquina que está no inventário é a que aparece no
painel de monitoramento.

Nasceu da fusão de duas ferramentas internas (um controle de toner e um monitor
de telas VNC) em uma plataforma coesa, pensada para o dia a dia real do setor de TI.

---

## 📸 Telas

| Dashboard | Monitoramento ao vivo |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Monitoramento](screenshots/monitoramento.png) |

| Inventário | Impressoras (SNMP) |
|---|---|
| ![Inventário](screenshots/inventario.png) | ![Impressoras](screenshots/inventario-impressora.png) |

| Relatório de consumo | Etiquetas com QR Code |
|---|---|
| ![Consumo](screenshots/relatorios-consumo.png) | ![Etiquetas](screenshots/relatorios-etiquetas.png) |

| Chamados | Integração WhatsApp |
|---|---|
| ![Chamados](screenshots/relatorios-chamados.png) | ![WhatsApp](screenshots/whatsapp.png) |

---

## ✨ Funcionalidades

### 📦 Inventário
- Cadastro de **máquinas**, **impressoras** e **toners** (criar / editar / remover)
- Busca em tempo real, filtro por setor e contador de resultados
- **Estoque de toner por modelo** com alerta de estoque baixo
- **Painel de pendências** (estoque baixo, impressora sem toner definido)
- **Histórico/auditoria** automático de cadastros, edições, remoções e chamados

### 📡 Monitoramento ao vivo
- Máquinas **agrupadas por setor**, com **status (online/offline)** e ping
- **Telemetria** por máquina: CPU, RAM, disco e tempo ligado (via WMI/DCOM)
- **Telas VNC ao vivo** dentro do painel, atualização automática
- Aviso de máquinas sem host configurado

### 🖥️ Tela remota (VNC) e ações
- **Visualizador VNC** embutido (ver e controlar a tela da máquina)
- Botão **Ctrl+Alt+Del** no visualizador
- Ações remotas (botão direito no card): **Reiniciar**, **Desligar**,
  **Cancelar desligamento** e **Enviar mensagem**

### 🖨️ Impressoras de rede (SNMP)
- Leitura automática de **nível de toner**, **contador de páginas** e **número de série**
- Abre a página de administração da impressora direto no navegador

### 💬 Integração com WhatsApp
- Conecta uma vez por QR Code e **envia pedidos de toner/reparo automaticamente**
  ao fornecedor, já com baixa de estoque e registro do chamado

### 📊 Relatórios
- **Inventário** e **chamados** exportados em **Excel** (.xlsx)
- **Consumo de toner**: gráfico de movimentação dos últimos meses
- **Etiquetas com QR Code** para impressão

### ⚙️ Geral
- Tema **escuro/claro**
- **Dados compartilhados** entre os usuários do mesmo computador
- **Backup**: exportar e importar todos os dados
- **Licenciamento** por assinatura com ativação por máquina

---

## 🛠️ Tecnologias

- **Electron** + **Node.js** (desktop Windows, sem servidor)
- **WMI/DCOM** (telemetria) e **ICMP** (status)
- **noVNC / protocolo RFB** (tela remota)
- **SNMP** (impressoras)
- **Baileys** (integração WhatsApp)
- **SheetJS** (Excel) e **QRCode**
- Criptografia **Ed25519** (licenciamento)

---

## 📄 Licença

© CentralTI. **Todos os direitos reservados.**

Este é um software **proprietário**. O código-fonte não é público. Não é
permitido copiar, distribuir, modificar ou usar o software sem autorização
expressa do autor. As imagens e textos deste repositório servem apenas para
demonstração do produto.

---

<p align="center">
  Desenvolvido por <b>João Leonardo</b> · para uso e licenciamento sob demanda.
</p>
