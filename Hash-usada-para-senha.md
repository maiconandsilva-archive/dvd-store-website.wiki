## Algoritmo
Através da biblioteca Python passlib, o algoritmo de hash utilizado para a senha é o [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) (_Password Based Key Derivation Function 2_ ou _Função de derivação de chave baseada em senha 2_ em tradução livre do inglês).

- Utiliza SHA512 HMAC
- O tamanho da Hash gerada é de 512 bits (64 bytes)
- No banco de dados a chave é armazenada no tipo BYTEA do Postgre.