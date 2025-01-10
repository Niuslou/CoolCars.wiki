
# Kompetenzstufe

![Kompetenzstufe Screenshot 1](https://github.com/user-attachments/assets/e88ac29a-cc3e-4f04-8421-33049a7f306d)

Ich denke Jann und ich befinden uns auf der Stufe AF1, aufgrund folgenden Codes:

```
const addCar = (newCar, cars) => {
    return [...cars, newCar];
};
```
Hier haben wir einen Spread-Operator verwendet, sodass die originale Liste unverändert bleibt.


![Kompetenzstufe Screenshot 2](https://github.com/user-attachments/assets/94187371-3ad7-4d8f-b9cb-2d1b5dc208c7)

Wir denken, dass wir hier auf der Stufe C3F sind.
```
cars.sort((a, b) => a.horsePower - b.horsePower);
```
Hier verwenden wir Lambda Ausdrücke um mehrere Argumente zu vergleichen.

![Kompetenzstufe Screenshot 3](https://github.com/user-attachments/assets/7afd9ba2-40b6-4b07-ac55-820301a33e8e)

Wir schätzen uns hier auf Stufe C4F oder C4E ein.

```
const filterCars = (cars, searchTerm) => {
    return cars.filter(car =>
        car.brand.toLowerCase().includes(searchTerm.toLowerCase())
    );
};
```
Auch wenn wir in diesem Beispiel nicht map() oder reduce() verwenden, denken wir dennoch, dass es unsere Fähigkeiten gut zeigt. Mithilfe von filter, toLowerCase und includes können wir nach einer beliebig eingegebenen Automarke suchen.

![Kompetenzstufe Screenshot 4](https://github.com/user-attachments/assets/1c5871a2-a75b-4f0d-9d2d-82ac4603f7e8)

Hier schätzen wir uns auf Stufe DF1 ein.

Der Grund dafür ist, dass wir z.B. alle Variablen klar benannt haben, immutable values verwenden und keine Redundanzen haben.

![Kompetenzstufe Screenshot 5](https://github.com/user-attachments/assets/722c0387-5220-4cd4-84ca-3a9b5f876456)

Hier schätzen wir uns auf Stufe DE2 ein.

```
const dynamicSortCars = (cars, sortAttribute, sortOrder) => {
    return [...cars].sort((a, b) => {
        if (sortOrder === "asc") {
            return a[sortAttribute] > b[sortAttribute] ? 1 : -1;
        } else {
            return a[sortAttribute] < b[sortAttribute] ? 1 : -1;
        }
    });
};

```
Wir haben die Sortier-Funktion so programmiert, dass sie für beliebige Attribute und Sortierordnungen angewendet werden kann. Sie ist deswegen dynamisch und wiederverwendbar, was die Leistung des Codes verbessert.