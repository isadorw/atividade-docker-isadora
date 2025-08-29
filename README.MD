# INSTRUÇÕES PARA TESTE

1. Execute: `docker-compose up -d`
2. Acesse o FTP:
   - **Host:** localhost
   - **Porta:** 21
   - **Usuário:** isadora
   - **Senha:** senha123
3. Envie qualquer arquivo `.html` via FTP
4. Acesse: `http://localhost:8080/nome-do-arquivo.html`
5. O arquivo aparecerá no navegador!

**VOLUME:** isadora-volume (compartilhado entre Nginx e FTP)

***Repositório feito por Isadora Ito para fins de atividade avaliativa acadêmica na UFMT (Universidade Federal de Mato Grosso).***