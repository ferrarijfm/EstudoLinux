# Estudos de Linux para operações de segurança

Anotações e um laboratório sobre permissões, processos, serviços, logs e rede no Linux. Para experimentar o conteúdo, comece pelo [laboratório de permissões](labs/lab01-permissions.md) em um ambiente de estudo.

| Pergunta | Material |
| --- | --- |
| Onde ficam os arquivos do sistema e as informações do kernel? | [Hierarquia de diretórios](filesystem/fhs-and-core-dirs.md) e [introdução ao /proc](filesystem/proc.basics.md) |
| Quem pode acessar um arquivo? | [Permissões](permissions/permissions-basics.md) e [usuários, grupos e sudo](permissions/users-groups-sudo.md) |
| Como identificar processos e entender sinais? | [Processos, sinais e jobs](processes/processes-signals-jobs.md) |
| Como verificar um serviço e consultar seus registros? | [systemctl](systemd-logs/systemdctl-basics.md) e [journalctl](systemd-logs/journalctl-cheatsheet.md) |
| Como investigar resolução de nomes e portas em escuta? | [DNS, HTTP e portas](networking/dns-http-ports.md) e [curl, dig e ss](networking/tools-curl-dig-ss.md) |
