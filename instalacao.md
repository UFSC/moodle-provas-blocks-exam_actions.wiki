[Apresentação](moodle_provas) | [Os módulos](modulos) | [Instalação](instalacao) | [CD de provas](cd_provas) | [Elaboração, aplicação e correção](prova)

# Configuração do Moodle de origem
1. Baixar e instalar o plugin local-exam_remote (https://github.com/UFSC/moodle-provas-local-exam_remote)
* Editar o script "cli/configure_remote.php" e ajustar as configurações, em particular o parâmetro "$token_ip_restriction" que define restrição de IP de onde são aceitas chamadas para este plugin (em princípio deveria apenas receber chamadas do Moodle Provas) e $email e $password
* Executar o script "cli/configure_remote.php" que configurará o acesso remoto ao Moodle de origem e apresentará dados a serem utilizados para posterior vinculação deste ambiente ao Moodle Provas

# Configuração do Moodle de Provas
1. Baixar e instalar os plugins:
  * local-exam_authorization (https://github.com/UFSC/moodle-provas-local-exam_authorization)
  * blocks-exam_actions (https://github.com/UFSC/moodle-provas-blocks-exam_actions)
* Executar o script "cli/configure_moodle_provas.php" que realizará diversas alterações na configuração do Moodle Provas e definirá os papeis correspondentes a fiscal (proctor) e monitor
* Incluir instância do bloco "Moodle Provas" na tela inicial do ambiente (Página inicial do site) (necessário para que esteja disponível a ação de "Liberar computador para realizar prova)"
* Incluir instância do bloco intitulado "Cursos" na página inicial do usuário (Minha página inicial padrão) para que ao entrar o usuário veja a lista de cursos nos quais ele está inscrito
* Incluir em config.php a linha "$CFG->defaultblocks_override = ':exam_actions';" para que seja automaticamente adicionado este bloco em cada curso Moodle que for criado (necessário para que estejam disponíveis diversas ações em nível de curso)
* Ajustar as configurações do módulo local-exam_authorization, em particular as instalações remotas de Moodle integradas ao Moodle Provas
* Alterar configurações do Moodle Provas de forma a ajustá-lo às necessidades da instituição
