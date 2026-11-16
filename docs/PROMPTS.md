# Prompts em destaque — NextUp

Construí o NextUp com o Claude Code, ao longo de 10 sessões. Estes são os prompts que melhor mostram como conduzi o trabalho: o enquadramento do problema, as decisões de produto, os bugs que encontrei usando o app e a organização do processo.

O resto do método está versionado neste repositório: o contexto que o agente lê a cada sessão em [`CLAUDE.md`](../CLAUDE.md), as skills em [`.claude/skills/`](../.claude/skills/) e as decisões técnicas, com o motivo de cada uma, na seção 10 de [`docs/PROJETO.md`](PROJETO.md).

Os prompts estão como foram escritos, sem correção.

---

## 1. Enquadrar o problema antes de escrever código

**Prompt #001, 11/09/2026.** O primeiro pedido define o problema, a tese do produto e as entregas, e pede que o projeto me ensine enquanto é construído.

```
Boa noite, Claude.
Tudo bem?

Claude, tenho um projeto que precisamos estruturar juntos de forma bem organizada e profissional, e para ele, quero que você tenha em mente que será meu primeiro projeto do tipo, então quero que você vá me ensinando conforme vamos fazendo ele, ok?

O projeto é o seguinte:
Atualmente, em parques conhecidos pelo mundo, as pessoas enfrentam grandes filas de espera, por exemplo, nos parques da disney, isso acontece de forma bem acentuada nos principais brinquedos e atrações, o que pode fazer com que os clientes e frequentadores percam grande parte daquela experiência mágica em filas e esperas desnecessárias.

Para contornar isso o que as pessoas fazem? É simples, uma pessoa fica de olho em um site que demonstra o tempo de espera atual para cada brinquedo e por whatsapp ou de alguma outra forma, avisa seus contratantes o brinquedo que tem menor fila de espera no momento e está mais próximo da pessoa .

Eu acredito que esse serviço possa ser substituido facilmente por um algorítmo e uma api que mostra pro usuário exatamente a mesma coisa que a pessoa que avisa o cliente faz.

Já tenho uma api para isso, é a ThemesPark.wiki, ela já nos permite selecionar o parque e mostra o tempo de espera para cada brinquedo.

Esse é o nosso projeto. Primeiro de tudo, quero que você me diga se isso é realmente viável e se é fazivel para uma pessoa que tem conhecimento em programação/desenvolvimento (intermediário), mas nunca trabalhou com api e dados dessa maneira. Segundo, isso será usado para estruturar o meu linkedin, será o meu projeto principal para conseguir empregos nessa área, então preciso que seja feito da forma mais profissional e atual possível. Terceiro, quero que você crie um .md que explicará tudo o que foi digitado nessa mensagem e futuramente a estrutura do nosso projeto quando decidida.

Além disso, quero que crie outro .md, que salvará todos os prompts usados por mim em qualquer conversa com o projeto aberto.

Entendido? Manda bala, então!
```

**O que resultou:** A API foi validada com chamadas reais antes de qualquer código: 35 de 35 atrações do Magic Kingdom têm fila e coordenada. Daí saiu a tese do produto: ranquear pelo custo total, caminhada mais fila, e não pela menor fila.

---

## 2. Ideias de produto, com triagem antes de implementar

**Prompt #037, 20/09/2026.** As ideias são minhas; a triagem mostra o cuidado de não prometer o que os dados não sustentam.

```
São algumas coisas:

Presonalização
-> Adicionar Filtros 
-> Escolha de radicalidade
-> Brinquedos Alvo
-> Repetir brinquedos (Sim ou não, escolha do usuário).

Features
-> Ao selecionar um parque, mapa muda automaticamente para as coordenadas do mapa
-> Melhorar a aparência do seletor e como ele funciona (hoje está em ordem alfabética. Será que é a melhor forma de ordenar?)
->Tela inicial apenas para selecionar o Parque
-> Pensar em mais coisas que entregam mais do que uma simples API (o que faz o site ser diferenciado?).

Essas são as ideias atuais.
```

**O que resultou:** Os campos reais da API foram investigados antes de prometer qualquer coisa. "Radicalidade" era impossível com os dados disponíveis e virou popularidade, medida pela fila média histórica. O mapa passou a enquadrar o parque escolhido. E rodar o app revelou um bug escondido desde a Fase 1: o Disneyland Paris devolvia erro 502, porque uma única atração sem coordenada derrubava as outras oitenta.

---

## 3. Um bug que a suíte de testes não pegava

**Prompt #042, 20/09/2026.** Achei usando o app de verdade, e o diagnóstico que escrevi estava certo.

```
Está funcional, porém pode melhorar.

Quando o usuário marca todas as 8 primeiras recomendações como Já fui e clica no botão atualizar (para atualizar a lista de atrações), o site não mostra mais nenhuma atração nova, acredito que ele ainda esteja acreditando que as 8 melhores são as visitadas, mas elas ficam ocultas e não são mostradas. Devemos resolver isso, tirando elas da lista de atrações momentaneamente (melhor forma de solução? se não, pode fazer de outro jeito)
```

**O que resultou:** A tela pedia as 8 melhores ao servidor e só depois escondia as visitadas, então as outras nunca chegavam. Passou a pedir todas e cortar depois de filtrar. A solução que sugeri, mandar as visitadas para a API, foi avaliada e recusada, para a personalização não sair do aparelho. O mock dos testes, que devolvia sempre oito atrações, foi corrigido, e três testes novos cobrem o caso.

---

## 4. Crítica de experiência, com a especificação da solução

**Prompt #044, 20/09/2026.** Aprovei o que funcionava, apontei o que não funcionava e descrevi como deveria ser.

```
Legal, gostei da forma que são exibidas depois que o usuário seleciona. Mas o mecânismo de seleção é falho, visto que o usuário não vê a lista toda e atrações do parque.

Crie abaixo do mapa uma parte onde o usuário irá entende que deve selecionar os alvos e dê a lista completa para ele.

Botão de mais, onde quando clicado aparece a lista suspensa ou algo do tipo.

O usuário deve conseguir remover alvos também.
```

**O que resultou:** O problema era maior que o descrito: 27 de 35 atrações não podiam ser marcadas como alvo. A seção passou a ficar sempre visível, com o catálogo completo e busca, e funciona antes do GPS, para a lista se montar a caminho do parque. Escrevendo o teste, apareceu mais um problema: a lista se reordenava sob o dedo de quem marcava. Isso também foi corrigido.

---

## 5. Transformar o que se repete em processo

**Prompt #048, 22/09/2026.** Em vez de repetir instruções a cada sessão, pedi para versionar o processo no repositório.

```
Claude, como eu adiciono skills ao meu projeto? Quero melhorar a forma que algumas coisas são feitas.
```

**O que resultou:** As duas primeiras skills do projeto, em `.claude/skills/`, criadas a partir do que de fato se repetia: `medir-antes-de-implementar`, que exige medição antes de escolher um algoritmo ou limiar, e `fechar-sessao`, que transforma o fechamento de cada sessão em checklist.

---

## 6. Questionar o próprio produto

**Prompt #061, 27/10/2026.** Com o app no ar, apontei que ele ainda não resolvia o problema principal, e propus os perfis de visitante que deveriam guiar o redesenho.

```
1. 
Acredito que os 3 cenários que você descreveu batem bem com as ideias que tenho.

A primeira de uma pessoa que tem um roteiro em mente, ela tem os brinquedo favoritos e tudo mais. Como o nosso site vai reagir a ela?

A segunda era a que mais me intrigava, tenho certeza que o magic kingdom funciona de forma completamente diferente com uma criança pequena. Talvez ela não consiga aproveitar todos os brinquedos, talvez ela prefira algo mais leve e tranquilo. Como vamos atacar esse perfil e principalmente, como vamos identificar esse perfil?

A terceira volta a bater na tecla de tempo, quando focar nos principais emais populares e quando focar num brinquedo que não é tão chamativo assim?

E ainda adiciono uma a mais: Se a pessoa escolher não tirar proveito de radicalidade ou então o contrário, como podemos captar isso e fazer ela ter o melhor proveito do parque?


Simplesmente ver o tempo de fila dos brinquedos não resolve o maior problema, isso é facilmente resolvido pela api que usamos, ela já mostra o tempo de fila e qualquer um consegue calcular mentalmente uma estimativa de qual o próximo brinquedo.
```

**O que resultou:** Os quatro cenários foram rodados com o código de produção sobre filas reais e confirmaram a crítica: o app sabia quanto cada atração custava, mas não quanto valia para quem perguntava. Disso nasceu a Fase 9: perguntas curtas de perfil, a altura da criança e o gosto por atrações tranquilas ou radicais, e uma curadoria própria de altura e intensidade das 35 atrações.
