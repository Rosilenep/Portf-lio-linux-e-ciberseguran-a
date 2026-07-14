                                               Laboratório - Sessão 1

Introdução ao Linux para Segurança e Comandos de Rede

Objetivo: o objetivo deste laboratório foi mapear e analisar a superfície de exposição de um servidor alvo na rede local, identificando a
interface de rede do próprio ambiente, listar os serviços em escuta e mapear um alvo remoto com o Nmap.

      Tarefas
      
      1. Aceder ao KillerCoda Ubuntu Playground para familiarização com o CLI
<img width="1594" height="778" alt="image" src="https://github.com/user-attachments/assets/e8821719-70f8-49d4-b882-a115d7f77ab5" />



      
      2. Executar o comando "ip a" e identificar o endereço IP da interface principal
Foi executado o comando "ip a" e a interface principal identificada foi: enp1s0 com o endereço IP: 172.30.1.2/24
<img width="773" height="374" alt="image" src="https://github.com/user-attachments/assets/17c5767d-3555-45ab-931b-f2535b9e62b2" />

      3. Usar o comando "ss -tuln" para listar todos os portos abertos em escuta no ambiente local
Foi executado o comando "ss -tuln" e foram identificadas 9 portas distintas em escuta ou associadas a sockets UDP no ambiente local: 53, 68, 546, 38579, 40205, 40200, 40300, 40305 e 22. O comando ss -tuln permitiu visualizar os serviços TCP em estado LISTEN e os sockets UDP em estado UNCONN.
<img width="1112" height="308" alt="image" src="https://github.com/user-attachments/assets/0e6fd038-9b6c-400e-b4d5-5568c7fc82c3" />

      4. Aceder à sala TryHackMe Further Nmap e iniciar a máquina alvo
<img width="1591" height="767" alt="image" src="https://github.com/user-attachments/assets/0efd4073-4070-406a-9ea3-80cb850c257a" />

      
      
     
      5. Executar um scan básico Nmap contra o alvo fornecido, com deteção de versões e scripts padrão
  Foi executado o comando com o indereço Ip do alvo : nmap -sV -sC 10.128.166.60 
  
  Número de portas abertas identificadas: o Nmap identificou 5 portas TCP abertas na máquina alvo -21/tcp; 53/tcp; 80/tcp; 135/tcp e 3389/tcp.

Serviços em execução em cada porta, versões detetadas pelo Nmap: 
a porta 21/tcp foi identificado o serviço ftp com a versão software FileZilla ftpd;
a Porta 53/tcp foi identificado o serviço domain com a versão Simple DNS Plus;
a Porta 80/tcp foi identificado o serviço http com a versão Microsoft IIS httpd 10.0;
a Porta 135/tcp foi identificado o serviço msrpc com a versão Microsoft Windows RPC e
a Porta 3389/tcp foi identificado o serviço ms-wbt-server com a versão Microsoft Terminal Services

Informações adicionais obtidas pelos scripts padrão
Porta 21 – FTP: login anónimo permitido (Anonymous FTP login allowed), sistema identificado como UNIX emulado pelo FileZilla, não foi possível obter a listagem de diretórios devido a timeout.
Porta 80 – HTTP: servidor Web identificado como Microsoft IIS 10.0., página apresentada com o título "IIS Windows Server", foi identificado o método HTTP TRACE, considerado potencialmente inseguro.
Porta 3389 – Remote Desktop (RDP)

Foram recolhidas as seguintes informações:

Nome do computador: WIN-SCAN;
Domínio NetBIOS: WIN-SCAN;
Nome DNS: win-scan;
Versão do sistema operativo: Windows 10.0.17763;
Sistema operativo identificado: Microsoft Windows;
Data e hora do sistema remoto: 2026-07-13 21:20:44 UTC;
Certificado SSL.

O Nmap identificou ainda um certificado SSL com as seguintes características: Common Name (CN) - win-scan
Válido desde 12/07/2026 Válido até 11/01/2027

Outras informações

Endereço MAC identificado: 06:C9:4C:59:26:33

O sistema operativo foi identificado como Microsoft Windows.

  <img width="1586" height="753" alt="image" src="https://github.com/user-attachments/assets/1de474c0-2512-4875-b377-d74a516bdcb0" />
  <img width="1584" height="755" alt="image" src="https://github.com/user-attachments/assets/004fa3ad-11f3-4344-9339-0fb538fc1a7b" />

     6. Completar os tasks

Todos os 15 tasks foram completados
<img width="1017" height="807" alt="image" src="https://github.com/user-attachments/assets/dc993bfe-eb5c-4e38-8f43-dd835b4d522c" />


     Conclusão


A realização deste laboratório permitiu compreender a utilização de comandos Linux para análise de interfaces e serviços de rede.
O comando "ip a" permitiu identificar as interfaces e os endereços IP do sistema local.
O comando "ss -tuln" possibilitou analisar os portos TCP e UDP em escuta.
Por fim, o Nmap foi utilizado para mapear a superfície de exposição da máquina alvo, permitindo identificar cinco portas abertas, os serviços em execução e as respetivas versões.

Esta análise representa uma etapa fundamental numa auditoria de segurança, uma vez que permite identificar os serviços expostos e recolher informações técnicas sobre o sistema analisado.


Nome: Rosilene de Pina

Data: 14/07/26








