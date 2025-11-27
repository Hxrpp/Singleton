Padrão Singleton

Disciplina: Linguagens e Técnicas de Programação III (LPIII)

Objetivo: Compreender e implementar o padrão de projeto criacional Singleton, responsável por controlar a criação de instâncias em um sistema.

1.1. O Problema que o Singleton se Propõe a Resolver

O padrão Singleton existe para garantir que somente uma instância de uma classe seja criada e utilizada durante toda a execução de um programa.

Em diversas situações, permitir a criação de múltiplos objetos de uma mesma classe pode gerar problemas, como:

Divergência de Estado: Cada objeto pode manter dados diferentes, causando comportamentos inesperados.

Uso Desnecessário de Recursos: Certos objetos são caros para criar repetidamente — como conexões com banco de dados ou serviços externos.

Quando o Singleton é Necessário?

O Singleton é recomendado quando algum componente possui um estado compartilhado ou gerencia um recurso global e, por isso, precisa de um ponto único de controle no sistema.

Exemplos de Uso no Mundo Real

Gerenciadores de Configurações: Uma classe que lê e armazena configurações da aplicação precisa fornecer sempre o mesmo conjunto de dados para todas as partes do sistema.

Sistemas de Log: Um único Logger evita que múltiplas instâncias tentem escrever ao mesmo tempo em um mesmo arquivo, mantendo os registros organizados e consistentes.

Controle de Recursos Compartilhados: Como um gerenciador de conexões, spool de impressão, ou acesso a um hardware específico.

1.2. Como o Singleton Soluciona o Problema

Para evitar que novas instâncias sejam criadas livremente, o Singleton estabelece uma série de regras:

Bloquear o Construtor: O construtor é declarado como privado, impedindo que outras partes do código criem objetos manualmente.

Criar um Método de Acesso Global: A classe disponibiliza um método estático (normalmente chamado getInstance()) que devolve a única instância existente.

Armazenar a Instância de Forma Controlada: Uma variável estática é responsável por guardar o objeto Singleton.

Inicialização Controlada (Lazy Loading): A instância só é criada quando alguém solicita pela primeira vez.

Segurança em Ambientes Multithread:

Quando várias threads chamam getInstance() ao mesmo tempo, existe risco de criar mais de uma instância.

Para evitar isso, a criação precisa ser envolvida por um mecanismo de sincronização, garantindo que apenas uma thread execute o bloco crítico por vez.

classDiagram
    class GerenciadorDePreferencias {
        - static unicaInstancia : GerenciadorDePreferencias
        - GerenciadorDePreferencias()
        + static obterInstancia() : GerenciadorDePreferencias
        + getCorTema() : String
        + definirCorTema(cor : String)
    }