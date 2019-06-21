## Návrh
### UseCase Diagram
![](https://github.com/mechno14/PB138-project/blob/master/images/useCase.png)
## Dátové modely
### Category
Trieda Category popisuje jednotlivé žánry filmov. Ku každému žánru patrí množina filmov. </br>

**Atribúty:**
* `String name` - názov kategórie
</br>

**Metódy:**
</br>

Getteri a setteri pre jednotlivé atribúty a metódy pre pridanie(`addMedium`) a odstránenie(`removeMedium`) média.

### Genre
Enum reprezentujúci jednotlivé žánre. Napríklad "Akčný", "Animovaný"...

### Medium
Trieda popisujúca jednotlivé médiá vo videotéke.</br>

**Atribúty:**
* `Long id` - unikátna číselná identifikácia daného média.
* `String name` - názov média.
* `MediumType mediumType` - na akom médiu(DVD, VHS...) je uchovávaný daný film/iné médium.
* `int length` - trvanie.
* `Category category` - do akej kategórie dané médium patrí.
* `Set<String> actors` - mená hercov.
* `Set<Genres> genres` - do akých žánrov médium patrí.
* `Year releaseYear` - rok vydania.
</br>

**Metódy:**
</br>

Getteri a setteri na jednotlivé atribúty.

### MediumType
Enum popisujúci úložné médium
</br>

**Hodnoty:**
* `DVD`
* `VHS`
* `USB`

