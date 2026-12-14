O teste barato é colocar a [[Formulação]] à prova. Traduzir a formulação à prática, dada a formulação temos o fluxo/arquitetura da solução.

Pegando o exemplo criado precisamos:
- Chance de irregularidade * Volume Recuperável = Prioridade da ligação.

# Arquitetura da PoC:
**Dados do cliente ->** 
	Extrações do comercial e do app
**Rotulagem com LLM ->** 
	Texto livre vira rótulo
**Modelo de Priorização ->** 
	Chance x Volume
**Fila com restrições ->** 
	Capacidade e regras
**Equipe de campo**
	Visitas do dia

O que fica fora da Poc:
- Escrita no sistema comercial, aprovação e risco levam mais tempo que a PoC inteira;
- Telemetria em tempo Real;
- Sem novo App;