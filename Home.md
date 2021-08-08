CZ: Systém pro komunikaci domácími zařízení typu IoT, servery a dalšími počítači, zobrazování jejich stavů a ovládání základních pokynů

# Cíle
 - [ ] Centralizovat informace ze všech zařízení
 - [ ] Zobrazovat shrnuté informace
 - [ ] Poskytovat informace o celkových stavech podle dílčích informací jednotlivých zařízení
 - [ ] Zařízení pro prevenci škod
   - [ ] Sledování rizikových scénářů
   - [ ] ToDo listy založené na scénářích
     - Např.: sílí vítr, upozornit na zkontrolování zatažení markýzy

# Architektura
Jádro které bude založené na ASP.NET, které bude napojovat aplikační logiky, které přes moduly komunikační logiky budou jednotlivá zařízení sdružovat do logických celků a vracet relevantní informace. K jádru pak z druhé strany vzniknou přístupové body na napojení do Google Home, webu, nebo čehokoli dalšího.