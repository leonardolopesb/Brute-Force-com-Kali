# Brute-Force-com-Kali

Projeto educacional de cibersegurança desenvolvido em laboratório isolado, com o objetivo de compreender técnicas de autenticação, testar credenciais fracas e observar medidas de mitigação.

## Objetivos

- Preparar um ambiente controlado com Kali Linux e Metasploitable 2.
- Realizar reconhecimento básico dos serviços disponibilizados pela máquina de laboratório.
- Demonstrar, de forma controlada, testes de autenticação em serviços FTP, HTTP/DVWA e SMB.
- Registrar resultados e refletir sobre riscos de senhas fracas, reutilização de credenciais e configurações inseguras.
- Identificar recomendações de prevenção e fortalecimento.

## Ambiente

- **Sistema de testes:** Kali Linux
- **Alvo de laboratório:** Metasploitable 2
- **Virtualização:** VirtualBox
- **Ferramentas:** Medusa, Nmap, enum4linux e smbclient
- **Rede:** interface/rede interna ou host-only, sem exposição à internet
- **IP de laboratório documentado:** `192.168.56.101` (ajuste conforme sua configuração)

> Execute os testes exclusivamente em máquinas próprias ou com autorização explícita. Não utilize estas listas ou procedimentos contra sistemas públicos ou de terceiros.

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| `users.txt` | Pequena lista de nomes de usuário para o cenário de laboratório. |
| `pass.txt` | Lista básica de senhas de teste. |
| `smb_users.txt` | Lista de usuários utilizada no cenário SMB. |
| `senhas_spray.txt` | Conjunto de senhas de teste para o exercício de password spraying. |
| `SEQUÊNCIA DE COMANDOS.md` | Anotações e sequência de etapas executadas durante a prática. |
| `enum4_output.txt` | Saída de enumeração, caso seja gerada e adicionada ao repositório. |
| `images/` | Capturas de tela e evidências (opcional). |

## Etapas do laboratório

1. **Preparação:** configurar as máquinas virtuais e confirmar que estão em uma rede isolada.
2. **Conectividade:** verificar se o Kali consegue alcançar o alvo.
3. **Reconhecimento:** identificar, dentro do escopo autorizado, os serviços de laboratório disponíveis.
4. **Enumeração:** observar informações expostas pelos serviços, incluindo compartilhamentos SMB.
5. **Testes controlados:** realizar os exercícios de autenticação previstos no laboratório, com listas pequenas e limites conservadores.
6. **Validação:** confirmar os resultados manualmente no ambiente vulnerável, sem acessar dados que não façam parte do exercício.
7. **Documentação:** registrar serviço, objetivo, resultado observado, evidência e possível mitigação.

## Principais aprendizados

- Senhas previsíveis e reutilizadas aumentam o risco de comprometimento.
- A exposição de serviços desnecessários amplia a superfície de ataque.
- Enumeração e autenticação devem ser monitoradas e limitadas.
- Um laboratório vulnerável permite estudar os riscos sem atingir sistemas reais.

## Recomendações de mitigação

- Utilizar senhas únicas e robustas e, quando possível, autenticação multifator.
- Aplicar limitação de tentativas, atrasos progressivos e alertas para padrões anômalos.
- Desabilitar serviços e contas padrão que não sejam necessários.
- Restringir serviços por firewall e segmentação de rede.
- Preferir protocolos seguros e manter sistemas atualizados.
- Monitorar logs de autenticação e revisar permissões de compartilhamentos.

## Como reproduzir

1. Instale o VirtualBox (ou outro virtualizador compatível).
2. Configure Kali Linux e Metasploitable 2 em uma rede **Host-only** ou interna.
3. Confirme o endereço IP atual do alvo e atualize as anotações locais.
4. Siga a documentação em `SEQUÊNCIA DE COMANDOS.md`, respeitando o escopo isolado.
5. Registre os resultados e as evidências na seção correspondente.

## Limitações

Este repositório contém material introdutório e listas pequenas para fins didáticos. Os resultados dependem da configuração das VMs, dos serviços habilitados e das credenciais presentes no ambiente. Não representa uma avaliação completa de segurança.

## Aviso

Todo o conteúdo é destinado a estudo e prática em ambiente próprio, isolado e autorizado. O autor não incentiva nem se responsabiliza pelo uso contra sistemas, contas ou redes sem permissão.

## Licença

MIT License.
