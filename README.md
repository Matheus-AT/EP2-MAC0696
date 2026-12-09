# EP2-MAC0696
# Exploração das vulnerabilidades CVE-2025-68664 e CVE-2024-11234
Este EP consiste em explorar duas vulnerabilidades conhecidas desde 2024, explicando seu funcionamento em uma apresentação oral, e mostrar possíveis correções.
Neste repositório, há uma pasta para cada vulnerabilidade, identificada por seu código, e em seu interior estão:

 - Dockerfile: o arquivo que constrói o container; 
 - requirements.txt: descreve as dependências em suas versões vulneráveis;
 - vuln.py: o código que explora a vulnerabilidade ;
 - patch.sh: o bashscript que aplica a correção; após ele, o vuln.py não funciona mais;
 - unpatch.sh: o bashscript que reverte a correção, possibilitando a exploração da vulnerabilidade novamente.

## CVE-2025-68664 — como executar a demonstração

A pasta `CVE-2025-68664/` traz, além dos arquivos acima (aqui o exploit se chama
`exploit.py`, não `vuln.py`):

 - `exploit.py`: o exploit em si. Simula uma aplicação que faz cache de mensagens
   (`dumps`/`loads`); o atacante controla só o `additional_kwargs` de um `AIMessage`
   (como viria da saída de um LLM via *prompt injection*) e, no round-trip, extrai
   um segredo do ambiente do servidor.
 - `workaround.py`: duas mitigações paliativas (pré-patch) segurando o ataque.
 - `RCA.md`: a análise de causa-raiz, apontando o trecho vulnerável vs. corrigido
   no código-fonte do `langchain-core`.
 - `WORKAROUNDS.md`: discussão das mitigações e suas limitações.

Requisito: ter o `docker` instalado. Todos os comandos abaixo rodam a partir da
pasta da CVE:

```bash
cd CVE-2025-68664

# 1. Exploração na versão VULNERÁVEL (langchain-core 0.3.80).
#    Reconstrói a imagem e roda o exploit -> deve terminar com ">>> VULNERAVEL".
./unpatch.sh

# 2. Mitigações paliativas na mesma versão vulnerável.
#    Roda o workaround.py dentro da imagem já construída no passo 1.
docker run --rm cve-2025-68664 python workaround.py

# 3. Aplicação do PATCH (langchain-core 0.3.81).
#    Reconstrói a imagem e roda o mesmo exploit -> deve terminar com ">>> Protegido".
./patch.sh
```

Para repetir a demonstração do zero, basta rodar `./unpatch.sh` de novo.

Observação: os scripts `patch.sh`/`unpatch.sh` reescrevem a versão do
`langchain-core` no `requirements.txt`. O estado versionado no git eh sempre a
versão vulnerável (`0.3.80`); se depois de testar o `requirements.txt` ficar em
`0.3.81`, eh só rodar `git restore CVE-2025-68664/requirements.txt`.
