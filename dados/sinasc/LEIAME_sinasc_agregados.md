# sinasc_agregados_2019_2024.csv

Contagens agregadas dos microdados do SINASC (OpenDataSUS, arquivos anuais SINASC_AAAA_csv.zip), 2019 a 2024,
feitas em 19/10/2026 sobre os 15.745.215 registros. Nenhum microdado foi guardado.

Colunas: `ano`, `chave`, `n`. A chave tem o formato `variavel|nivel1|nivel2`:

| prefixo | o que conta | níveis |
|---|---|---|
| `h` | hora do nascimento | PARTO (1 vaginal, 2 cesárea, 9 ignorado, x vazio) \| hora 00-23 (xx = vazia) |
| `im` | idade da mãe | idade em anos (x = vazia) |
| `ip` | idade do pai | idade em anos (x = vazia; campo mal preenchido) |
| `sg` | semanas de gestação (SEMAGESTAC) | PARTO \| semanas |
| `ge` | faixa de gestação (GESTACAO) | código 1-6, 9 |
| `pe` | peso ao nascer | faixa de 50 g (piso) |
| `sx` | sexo | 1 masculino, 2 feminino, 0 ignorado |
| `gr` | tipo de gravidez | 1 única, 2 dupla, 3 tripla ou mais, 9 ignorada \| idade da mãe |
| `fv` | filhos vivos anteriores (QTDFILVIVO) | quantidade \| idade da mãe |
| `uf` | UF de residência da mãe (2 primeiros dígitos de CODMUNRES) | UF \| PARTO |
| `cs` | consultas de pré-natal (CONSULTAS) | código |

Usado pela série SINASC do 365 Probabilidades (#145, #147, #159, #166, #176, #182, #189, #196 e reserva).
