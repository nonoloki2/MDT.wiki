 MDT 8443: a sequência de tarefas é interrompida após a reinicialização

Encruzilhada_by_bdk14
Sintoma

Você está implantando o Windows (qualquer versão do cliente para o servidor) usando o MDT. Depois de formatar o disco, aplicar o WIM, patches e drivers, a máquina reinicializa o Windows e continua a instalar o material. Outra reinicialização planejada ocorre, mas depois de entrar no Windows, nada mais aconteceu! Nenhuma barra de progresso do MDT, nenhum movimento da CPU... Nada!

Uma verificação rápida na unidade C: permite descobrir que a implantação parou repentinamente:

imagem


A leitura do arquivo de log localizado em C:\MININT\SMSOSD\OSDLOGS\BDD.log indica que a última linha é RUN: regsvr32.exe /s "C:\Users\ADMINI~1\AppData\Local\Temp\1\Tools\ x64\Microsoft.BDD.Utility.dll" ou Sequenciador de Tarefas SMS já encontrado em C:\MININT\Tools\X64 dependendo do seu método de implantação.

imagem

O que diabos deu errado aqui? Presumivelmente, um ataque do sindicato contra um token filtrado fraco… ou talvez uma atualização cumulativa…


Remediação

Para corrigir rapidamente sua implantação travada, abra Regedit.exe e navegue até HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\FilterAdministratorToken

se o valor for definido como 1, altere-o de volta para 0 e reinicie !

imagem

Tambores rolam .. Bang !!!! O MDT está de volta aos trilhos!

imagem

Integração MDT

Para garantir que o MDT não pare mais, adicionaremos a chave do registro à nossa sequência de tarefas com falha. Não posso recomendar um local específico para injetá-lo, pois não tenho ideia do que é responsável por essa alteração no registro.

Mas para estar realmente seguro, coloque seu comando logo antes da reinicialização com falha.

imagem

Clique no botão Adicionar e escolha Executar linha de comando no submenu Geral

O comando a ser inserido é: cmd /c reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v FilterAdministratorToken /t REG_DWORD /d 0 /f

Depois de fazer isso, você deve estar seguro executando sua sequência de tarefas sem interromper o problema. Apenas sente-se, relaxe e divirta-se!


O que aconteceu nos bastidores

Desde que a Microsoft introduziu o UAC nos dias do Vista, as contas do Windows são todas construídas em torno de dois tokens. O token padrão (não administrador) e o token elevado (administrador). Mesmo se você for um administrador, o UAC avisará se você precisar fazer algo que exija privilégios elevados. Depois de validar o UAC, ele mudará sua conta para o token elevado e iniciará a tarefa solicitada.

Como você deve saber, o MDT usa a conta de administrador para implantar o Windows. Para evitar o prompt do UAC, a chave de registro que usamos antes é incluída no Unattend.xml e executada durante a primeira inicialização do Windows.

imagem

Na maioria dos casos, isso é suficiente, mas de tempos em tempos algo durante a implantação altera o valor do registro para 1, recuperando a conta do administrador para seu token padrão não administrativo! Com um token padrão, o MDT não consegue registrar seu próprio .dll e falha silenciosamente…  
