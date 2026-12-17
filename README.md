<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Licenças" width="100%"></a>

# 🔐 Nexora Licenças · Controle dos Clientes

![Uso](https://img.shields.io/badge/Plataforma_interna-ffc94d?style=for-the-badge&labelColor=0a0720)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Segurança](https://img.shields.io/badge/Assinatura-Ed25519-0a0720?style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** O código-fonte é mantido em ambiente privado. Este documento explica como os sistemas Nexora ficam sob controle depois de vendidos.

---

## 📸 Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/licencas_painel.jpg" alt="Nexora Licenças: licenças em uso, vencimentos e conexões de cada cliente" width="100%"><br><sub>Nexora Licenças: licenças em uso, vencimentos e conexões de cada cliente</sub></td><td width="50%" valign="top"><img src="docs/telas/licencas_licenca.jpg" alt="Ficha da licença com instalações, validade e histórico" width="100%"><br><sub>Ficha da licença com instalações, validade e histórico</sub></td></tr>
</table>

---

## 🎯 Para que serve

Quando um sistema é vendido e instalado no servidor do cliente, quem vendeu costuma perder o controle: não sabe se está em uso, em quantas máquinas, nem consegue suspender quando o contrato acaba.

O **Nexora Licenças** é a central que resolve isso para os produtos da Nexora Team.

---

## ⚙️ Funcionalidades

* **Uma licença por cliente e por produto**, com validade e plano.
* **Acompanhamento:** cada instalação avisa a central de tempos em tempos, então dá para ver quem está ativo e quando foi o último contato.
* **Suspender e liberar com um clique**, com a mensagem que o cliente vai ver na tela.
* **Funciona sem internet por um período:** se a central sair do ar, o cliente continua trabalhando até o fim da tolerância.

---

## 🧠 Engenharia

* **Respostas assinadas digitalmente (Ed25519):** o sistema do cliente só aceita a resposta verdadeira da central, então não dá para falsificar uma licença.
* **Módulo cliente reutilizável:** o mesmo componente vai dentro do **Nexora Estoque**, do **Nexora Refeitório**, do **Nexora Rádio** e do **Nexora Agenda** (chaves AGND-).
* O **Nexora Studio**, que é assinatura hospedada, é controlado pelo próprio painel de assinaturas.

---

## 📋 Detalhes da licença

* **Validade e número de computadores** por cliente, com aviso dentro do sistema antes de vencer.
* **Até 7 dias sem internet:** o cliente continua trabalhando enquanto a central não responde.
* **Painel do dono:** licenças em uso, vencimentos, última conexão de cada instalação e histórico.
* **Atualizações do banco de dados sem perder informação** em cada nova versão dos produtos.

---

## 🛠️ Stack

`Python` • `Flask` • `SQLAlchemy` • `Ed25519` • `REST API` • `Dart (módulo do app)`

---

## ✅ Qualidade

**86 testes automatizados**, revisados em dezembro de 2026. Cada tela é aberta com cada perfil (sem login, operador, gestor, auditor e administrador) para conferir quem entra e quem é barrado, inclusive nos envios, e os fluxos completos são testados do começo ao fim.

### 🆕 Novidades (dezembro de 2026)

- Teste de carga com 2 mil clientes e 3 mil licenças: painel de 3,1 s para 0,38 s, licenças de 3,9 s para 0,21 s e clientes de 1,6 s para 0,13 s.
- Listas com 50 por página, mantendo os filtros ao trocar de página.
- 3.000 sistemas conferindo a licença ao mesmo tempo, sem nenhum erro.
- Excluir cliente agora é excluir de verdade, quando as licenças dele estão suspensas.

---

<div align="center">

### 💬 Quer um sistema com licença e suporte acompanhados?

Todo produto Nexora vem com licença, atualizações e suporte direto comigo.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Licen%C3%A7as%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Licen%C3%A7as%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
