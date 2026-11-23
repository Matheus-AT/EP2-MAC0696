# EP2-MAC0696
# Exploração das vulnerabilidades CVE-2025-68664 e CVE-2024-11234
Este EP consiste em explorar duas vulnerabilidades conhecidas desde 2024, explicando seu funcionamento em uma apresentação oral, e mostrar possíveis correções.
Neste repositório, há uma pasta para cada vulnerabilidade, identificada por seu código, e em seu interior estão:

 - Dockerfile: o arquivo que constrói o container; 
 - requirements.txt: descreve as dependências em suas versões vulneráveis;
 - vuln.py: o código que explora a vulnerabilidade ;
 - patch.sh: o bashscript que aplica a correção; após ele, o vuln.py não funciona mais;
 - unpatch.sh: o bashscript que reverte a correção, possibilitando a exploração da vulnerabilidade novamente.
