# festival

Descreva aqui as alterações/correções que fez

Primerio começei por ordenar os dias de forma crescente, essas alterações foram feitas no models.py

Adicionei o campo de acessibilidade, adicionei ao forms,py, views.py e urls.py 

Depois começei a fazer a implementação do CRUD(Criar, Apagar e Editar) no Criar Concerto

A linha ordering = ["dia__data", "hora"] define a ordem por defeito dos concertos quando se faz uma query — primeiro pela data do dia, depois pela hora. O __ serve para chegar ao campo data através da ForeignKey para Dia. Quando experimentei retirar a linha, os concertos passaram a aparecer pela ordem em que foram criados na base de dados, em vez de cronologicamente. Se trocar para ["hora", "dia__data"], ordena pela hora primeiro, o que faz com que um concerto às 19:00 do dia 11 apareça antes de um às 20:00 do dia 9. Já com ["-dia__data", "hora"], o sinal de menos inverte a ordem e mostra os dias do último para o primeiro.