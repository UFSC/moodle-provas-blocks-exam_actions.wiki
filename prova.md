[Apresentação](moodle_provas) | [Os módulos](modulos) | [Instalação](instalacao) | [CD de provas](cd_provas) | [Elaboração, aplicação e correção](prova)

# Elaboração de prova
Para elaborar uma prova o usuário deve ter a permissão "local/exam_remote:write_exam" no curso Moodle de interesse do Moodle de origem. Os passos para elaboração de uma prova são:
1. O usuário acessa o Moodle de Provas (na configuração do Moodle Provas é possível estabeleder restrições de IP para os locais a partir dos quais é possível editar uma prova).
* Caso o curso Moodle não esteja ainda disponível no Moodle Provas, sua disponibilização pode ser feita via opçao "Disponibilizar novo curso no Moodle Provas" da caixa "Moodle Provas" da página inicial do usuário ("Minha página inicial"). Para tal o curso Moodle deve estar visível no Moodle de Origem.
* O usuário compõe a prova utilizando os recursos oferecidos pelo Moodle, a exemplo do módulo Questionário (Quiz). Opcionalmente podem ser disponibilizados outros materiais de apoio para a realização da prova.

# Aplicação de prova
No dia da aplicação de uma prova:
1. O usuário que tenha permissão de edição do curso Moodle acessa o Moodle de Provas e altera a opção "Visível" da configuração do curso de forma permitir o acesso dos estudantes (ver opção "Editar configurações" na caixa de "Administração" da curso).
* Nos polos, o CD de Provas (ou pendrive) é utilizado para carga do sistema operacional nos computadores. É necessário um CD/pendrive para cada computador, sendo que o CD/pendrive deve permanecer no leitor durante todo o tempo.
* Após a carga do CD/pendrive de provas, automaticamente é aberto o navegador Firefox e carregada a página inicial do Moodle Provas.
* O usuário que tenha permissão para aplicar a prova acessa o Moodle Provas de qualquer computador disponível e gera uma chave de acesso (opção "Gerar chave de acesso") que é necessária para liberar os computadores para realizar prova. Algumas características das chaves de acesso:
  * uma chave de acesso pode ser utilizada para liberar diversos computadores
  * podem ser geradas mais de uma chave de acesso para uma mesma prova
  * elas tem tempo de vida (validade) curto (minutos), definido quando de sua geração
  * são associadas a um curso Moodle específico, só podendo ser utilizada para acesso a este curso
  * podem ser confinadas à rede local, ou seja, no momento de sua geração pode-se optar por indicar que ela só pode ser utilizada em computadores que estejam na mesma rede do computador utilizado para sua geração.
* O responsável pela aplicação da prova divulga a chave de acesso para os estudantes de forma que eles próprios possam executar a operação de liberação dos computadores para realização de provas. Alternativamente o próprio responsável pode passar de computador em computador e realizar o procedimento de liberação, seja digitando a chave de acesso anteriormente gerada ou realizando a operação de geração de chave de acesso em cada um dos computadores.
* Após tomar conhecimento da chave de acesso, o estudante clica em "Liberar computador" e digita chave de acesso fornecida, liberando, assim, o computador.
* O estudante autentica-se normalmente no Moodle, passando a ter acesso exclusivamente ao curso Moodle correspondente à chave de acesso utilizada para liberar o computador.

# Correção da prova
Após a realização de uma prova, sugere-se que a correção seja feita no Moodle de origem. As atividades que compõem a prova podem ser transferidas (exportadas) para o Moodle de origem (ver opção "Exportar atividades" no contexto do curso Moodle correspondente à prova) por alguém que tenha permissão de edição da prova.