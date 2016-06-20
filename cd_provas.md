[Apresentação](moodle_provas) | [Os módulos](modulos) | [Instalação](instalacao) | [CD de provas](cd_provas) | [Elaboração, aplicação e correção](prova)

CD de Provas
============

O CD de Provas contém uma distribuição do sistema operacional Linux (Ubuntu) no formato "Live CD". Esta distribuição não precisa ser instalada no disco rígido do computador uma vez que o sistema operacional completo é executado diretamente a partir do CD e da memória RAM (é necessário um CD para cada computador). Desta forma, não é necessária nem é realizada qualquer alteração no disco rígido nem no sistema operacional que esteja instalado no computador que será utilizado para realizar uma prova. A única alteração que talvez seja necessária é a ativação na BIOS (Basic Input/Output System) da capacidade de carga de sistema operacional via CD (detalhes sobre esta ativação estão fora do escopo deste texto pois é muito dependente da marca e modelo do computador, devendo ser buscado auxílio de um técnico em informática em caso de necessidade).

Ao carregar o sistema operacional do CD, o computador é transformado numa espécie de quiosque, ou seja, são impostas diversas limitações e restrições quanto aos recursos disponíveis. Deixam de estar disponíveis os dados armazenados no disco rígido e não é possível a leitura de dados de pendrives e CDs. A comunicação entre computadores também é bloqueada e, em consequência, o acesso à Internet. O único endereço acessível é do Moodle Provas.

O CD de Provas não contém as provas em si. Ele apenas define um canal seguro de comunicação entre o computador onde será realizada a prova e o Moodle Provas. Sendo assim há a necessidade de conexão constante via Internet entre o computador e o Moodle Provas.

Instruções para geração do CD de provas (Live CD) podem ser encontrados em https://github.com/UFSC/moodle-provas-livecd-provas/wiki/home. O código fonte utilizado para geração está em https://github.com/UFSC/moodle-provas-livecd-provas/tree/master.
