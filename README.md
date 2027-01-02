<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Licenças" width="100%"></a>

# Nexora Licenças · Controle dos clientes

![Uso](https://img.shields.io/badge/Plataforma_interna-ffc94d?style=for-the-badge&labelColor=0a0720)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Segurança](https://img.shields.io/badge/Assinatura-Ed25519-0a0720?style=for-the-badge&labelColor=0a0720)

> Repositório vitrine. O código-fonte é mantido em ambiente privado. Este documento explica como os sistemas Nexora ficam sob controle depois de vendidos.

---

## Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/licencas_painel.jpg" alt="Nexora Licenças: licenças em uso, vencimentos e conexões de cada cliente" width="100%"><br><sub>Nexora Licenças: licenças em uso, vencimentos e conexões de cada cliente</sub></td><td width="50%" valign="top"><img src="docs/telas/licencas_licenca.jpg" alt="Ficha da licença com instalações, validade e histórico" width="100%"><br><sub>Ficha da licença com instalações, validade e histórico</sub></td></tr>
<tr><td colspan="2" valign="top"><img src="docs/telas/licencas_diagnostico.jpg" alt="Diagnóstico da central: erros com código, testes do servidor e a última cópia de segurança" width="100%"><br><sub>Diagnóstico da central: erros com código, testes do servidor e a última cópia de segurança</sub></td></tr>
</table>

---

## Para que serve

Quando um sistema é vendido e instalado no servidor do cliente, quem vendeu costuma perder o controle: não sabe se está em uso, em quantas máquinas, nem consegue suspender quando o contrato acaba.

O Nexora Licenças é a central que resolve isso para os produtos da Nexora Team.

---

## Funcionalidades

* Uma licença por cliente e por produto, com validade e plano.
* Acompanhamento: cada instalação avisa a central de tempos em tempos, então dá para ver quem está ativo e quando foi o último contato.
* Suspender e liberar com um clique, com a mensagem que o cliente vai ver na tela.
* Renovar várias licenças de uma vez, com o aviso do WhatsApp pronto para cada cliente.
* Resumo do mês em PDF e usuários com perfis diferentes.
* Funciona sem internet por um período: se a central sair do ar, o cliente continua trabalhando até o fim da tolerância.

---

## Engenharia

* Respostas assinadas digitalmente (Ed25519): o sistema do cliente só aceita a resposta verdadeira da central, então não dá para falsificar uma licença.
* Módulo cliente reutilizável: o mesmo componente vai dentro do Nexora Estoque, do Nexora Refeitório, do Nexora Rádio e do Nexora Agenda (chaves AGND-).
* O Nexora Studio, que é assinatura hospedada, é controlado pelo próprio painel de assinaturas.

---

## Detalhes da licença

* Validade e número de computadores por cliente, com aviso dentro do sistema antes de vencer.
* Até 7 dias sem internet: o cliente continua trabalhando enquanto a central não responde.
* Painel do dono: licenças em uso, vencimentos, última conexão de cada instalação e histórico.
* Atualizações do banco de dados sem perder informação em cada nova versão dos produtos.

---

## Stack

`TypeScript` • `Node.js` • `NestJS` • `Prisma` • `PostgreSQL` • `Next.js 16` • `React 19` • `Tailwind CSS` • `shadcn/ui` • `Ed25519` • `API REST` • `Dart (módulo do app)` • `Docker Compose` • `Vitest` • `Playwright` • `axe-core` • `GitHub Actions`

---

## O comercial

<table>
<tr>
<td width="34%" valign="top"><a href="https://www.instagram.com/_nexorateam/"><img src="docs/telas/comercial.jpg" alt="Capa do comercial do Nexora Licenças" width="100%"></a></td>
<td valign="middle">

Seu programa roda em doze computadores: quantos pagam? O comercial se passa numa sala de servidores e mostra a central em uso, com a validade e as instalações de cada cliente.

Fiz o vídeo do roteiro ao som: cenário, luz e câmera em 3D no Blender, e a tela é a do sistema funcionando, com dados fictícios.

[Assistir no Instagram @_nexorateam](https://www.instagram.com/_nexorateam/)

</td>
</tr>
</table>

## Qualidade

823 testes automatizados, no servidor e no navegador (computador e celular), rodados em 31/12/2026. Cada tela é aberta com cada perfil (sem login e dono da central) para conferir quem entra e quem é barrado, inclusive nos envios.

Antes de cada versão eu ataco o próprio sistema: nas 355 tentativas feitas contra os seis sistemas web da Nexora, todas foram barradas. Nenhuma biblioteca com falha conhecida (`npm audit`) e nenhuma violação de acessibilidade (`axe-core`).

### Novidades (dezembro de 2026)

- Renovação de várias licenças de uma vez, com aviso pelo WhatsApp antes de vencer.
- Produtos cadastrados pela tela, usuários com perfis, entrada em duas etapas e resumo do mês em PDF.
- Reescrito em TypeScript, com Next.js 16, React 19, NestJS, Prisma e PostgreSQL. O visual e todas as funções foram mantidos e conferidos tela a tela.
- Tela de Diagnóstico, só para o administrador: cada erro com um código, testes do servidor na hora, telas lentas e a última cópia de segurança. Não guarda nome, IP nem o que a pessoa digitou, e some em 90 dias.
- Teste de estresse com 5 mil licenças e 4 mil clientes, com 600 acessos ao mesmo tempo, sem nenhum erro.
- Cópia de segurança diária com restauração testada, e tudo sobe com `docker compose up`.
- Listas com 50 por página, mantendo os filtros ao trocar de página.
- Excluir cliente agora é excluir de verdade, quando as licenças dele estão suspensas.

---

<div align="center">

### Quer um sistema com licença e suporte acompanhados?

Todo produto Nexora vem com licença, atualizações e suporte direto comigo.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Licen%C3%A7as)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Licen%C3%A7as."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

[Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Licen%C3%A7as)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Licen%C3%A7as.) · [Abrir o portfólio 3D](https://heitorfmelo.github.io) · [Ver todos os produtos](https://github.com/heitorfmelo)

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
