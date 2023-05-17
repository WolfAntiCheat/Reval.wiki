### Começamos com a auth da Reval-API

* URL: api.reval.net/api/get-token
* Método: GET
* Query: username={username}&password={password}
* Resultado: api.reval.net/api/get-token?username={username}&password={password}
* Exemplo: https://api.reval.net/api/get-token?username=Lula&password=Molusco ou http://api.reval.net/api/get-token?username=Lula&password=Molusco

### Resposta

`{`
    `"access_token": "eYACF5FnmA8SyPjkT26rft6dEhwtKqBmxMk-NIhvcPJTrm3hj5xQGr5uFdAMClTptDO4518R0cH9EuuqJSh7ZkVUOwY1jOroShbYwYKuJR82QEUbvaoe_626_pmJQNcriAs6SjjdTH2vpaCv5kvmSrKTW4XtAkoBE0mn7IBsgMv3UogV0XrSNxKuLo7xmRNq0Rtgqy7pAoILrDaK_U_aRGyncQ11eB9p4t_q5tEZmcfsZAhUtdeL7KU4NwCjpASa77l6NiX5b8Ld5UbDZItbL48M5ytGRS-EsAK-U_ppI3tYHgBPNVl8kpSk1O8j97zs1XXSj_SDHz27XpU3QfsdLEoLcG0d0EKCVl8XlMZyjmCxghnQDnJUHKRFsFIISr2A3NLT2gWKsL7ilS4nNuJgbWihm-BMiYx72JtgAVGKmxMsdCBlBhpd65iXn2h5docTyVGD2qoG4-V3hBt9e5uruuA",`
    `"token_type": "bearer",`
    `"expires_in": "86399",`
    `"codigo_reval": "104270"`
`}`