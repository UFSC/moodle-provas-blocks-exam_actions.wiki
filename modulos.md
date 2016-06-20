[Apresentação](moodle_provas) | [Os módulos](modulos) | [Instalação](instalacao) | [CD de provas](cd_provas) | [Elaboração, aplicação e correção](prova)

# Módulos que compõem a arquitetura do Moodle Provas

A arquitetura do Moodle Provas é baseada de 3 módulos:
* [local/exam_authorization](https://gitlab.setic.ufsc.br/moodle-provas/local-exam_authorization)
* [block/exam_actions](https://gitlab.setic.ufsc.br/moodle-provas/blocks-exam_actions)
* [local/exam_remote](https://gitlab.setic.ufsc.br/moodle-provas/local-exam_remote)

A imagem abaixo apresenta a relação entre eles.

![moodle_provas2](https://github.com/UFSC/moodle-provas-blocks-exam_actions/wiki/moodle_provas2.png)

## [local/exam_authorization](https://github.com/UFSC/moodle-provas-local-exam_authorization)

Este módulo deve ser instalado no Moodle Provas, sendo responsável por todo o controle de autorização de acessos aos cursos. Ele implementa um observador para o evento “user_loggedin”, o qual dispara ação que verifica as funções que o usuário tem e em quais cursos, e ajusta as inscrições de forma a refletir as permissões referentes a cada função. Esta verificação de funções é feita com base nos papéis/permissões que o usuário tem no Moodle de origem (ver módulo local/exam_remote).

Há diversos parâmetros de configuração neste módulo, dentre os quais as vinculações entre o Moodle Provas e Moodle de origem (um ou mais).

## [block/exam_actions](https://github.com/UFSC/moodle-provas-blocks-exam_actions)

Este módulo deve ser instalado no Moodle Provas. Ele implementa diversas ações que podem ser realizadas por editores, fiscais e monitores de provas, dentre elas:

* Gerar chave de acesso
* Liberar computador para realizar prova
* Disponibilizar novo curso no Moodle Provas
* Revisar inscrições de estudantes num curso
* Sincronizar grupos remotos
* Monitorar prova (visualizar relatórios)
* Exportar atividades que compõem a prova para o Moodle de origem

As opções estão disponíveis aos usuários em função de suas permissões no Moodle Provas e em função do contexto onde o bloco está: de curso, da página do usuário ou na página inicial (ver detalhes na seção sobre instalação).

## [local/exam_remote](https://github.com/UFSC/moodle-provas-local-exam_remote)

Módulo a ser instalado no Moodle de origem. Ele implementa os webservices necessários para o funcionamento dos dois módulos anteriores. Este módulo também define permissões no Moodle de origem que devem ser atribuídas aos papéis de forma a identificar quem deve exercer os papéis de editor, fiscal, monitor e estudante no Moodle Provas.