📘 Sistema de Controle de Crianças – Ministério Infantil

Este projeto tem como objetivo apoiar o departamento infantil da igreja, oferecendo um sistema simples e eficiente para controle de presença, segurança e organização das crianças durante os cultos.

O sistema é desenvolvido em Java (backend) com possibilidade de JavaScript/HTML/CSS (frontend).

🎯 Objetivo do Sistema

O sistema permite:

Cadastro de crianças

Registro de presença no culto

Chamada da criança na saída

Exibição na tela da sala infantil informando que o responsável está aguardando

Organização e segurança no fluxo de entrada e saída

🧩 Funcionalidades Principais
1. Cadastro de Criança

Ao chegar, a criança é registrada com:

Nome

Nome do responsável (pai, mãe ou outro)

Status de presença

Se a criança já tiver cadastro, basta marcá-la como presente.

2. Presença no Culto

O sistema controla quais crianças estão presentes.
A variável booleana presente é usada para definir:

true – está na sala

false – não está

3. Chamada para Saída

Quando o responsável chega no final do culto:

A equipe busca a criança no sistema

O nome dela aparece na tela da sala

A equipe entrega a criança ao responsável

Esse fluxo reduz erros e aumenta a segurança.

🏗️ Estrutura do Projeto
/src
 └── br.igreja.kids
     ├── Crianca.java
     ├── CadastroService.java
     ├── ChamadoService.java
     └── Main.java

Classes
Crianca

Representa a criança cadastrada.
Atributos:

nome

nomeResponsavel

presente (boolean)

CadastroService

Responsável por:

Cadastrar crianças

Procurar crianças

Marcar presença

ChamadoService

Responsável por:

Solicitar criança na saída

Exibir chamada na tela (em versão futura com frontend)

Main

Ponto inicial do sistema (versão console).
Pode ser expandido para integração com frontend.

⚙️ Tecnologias Utilizadas

Java 17+

IntelliJ IDEA

JavaScript/HTML/CSS para futura interface visual

(tentarei no futuro) Spring Boot, banco de dados e API REST



O sistema funcionará inicialmente pelo console.

📌 Próximos Passos (Roadmap)

Criar interface web simples com HTML/JS

Conectar o front ao Java

Integrar com banco de dados (H2 ou MySQL)

Criar tela para chamadas em tempo real

Acesso com login para equipe do ministério infantil

Geração de relatórios (presença por culto, por criança, por mês)

🤝 Contribuições

Contribuições são bem-vindas!
Fique à vontade para abrir issues, sugerir melhorias ou enviar Pull Requests.

📄 Licença

Esse projeto pode ser usado livremente para fins ministeriais e educacionais.
