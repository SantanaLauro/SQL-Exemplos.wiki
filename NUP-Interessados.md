**OLA UHAUAHAU**

* uahaua
* uahauha


![nome da imagem](https://github.com/SantanaLauro/SQL-Exemplos/blob/3ec23438abb9bdc4803b9efbf0cf966d2bfcfd4b/imagens/Captura%20de%20tela%202023-03-01%20180209.png)

auahuaha

texto normal

uahaua

***

uahaua

```SQL
select v_pj.numero as numero_pj,
v_cp.nome as classe_nacional,
v_oj.nome as orgao_julgador,
v_oj.instancia as instancia,
(select v_tass.nome from sapiens.v_assuntos v_ass inner join sapiens.v_tipos_assuntos v_tass on
v_tass.id = v_ass.tipos_assuntos_id where v_ass.id = (select max(id) from sapiens.v_assuntos
where pastas_id = V_P.id and principal = 1)) as assunto,
v_p.id as v_p_id,
v_p.nup as nup,
v_prep.nome as entidade,
v_pj.valor_causa
from sapiens.v_processos_judiciais v_pj
left join sapiens.v_classes_processuais v_cp on v_pj.classes_processuais_id = v_cp.id
left join sapiens.v_orgaos_julgadores v_oj on v_pj.orgaos_julgadores_id = v_oj.id
left join sapiens.v_pastas v_p on v_p.processos_judiciais_id = v_pj.id
left join sapiens.v_pessoas v_prep on v_p.pessoas_representadas_id = v_prep.id
left join sapiens.v_interessados v_int on v_int.pastas_id = v_p.id
left join sapiens.v_pessoas v_pint on v_int.pessoas_id = v_pint.id
left join sapiens.v_modalidades_interessados v_moi on v_int.modalidades_interessados_id = v_moi.id
left join sapiens.v_assuntos v_ass on v_ass.pastas_id = v_p.id
inner join sapiens.v_tipos_assuntos v_tass on v_ass.tipos_assuntos_id = v_tass.id
where v_ass.principal = 1
and (v_pint.nome like '%INSS%')

```