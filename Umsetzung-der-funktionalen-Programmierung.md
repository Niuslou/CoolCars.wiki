# Umsetzung der funktionalen Programmierung

### **Features**
- **Frontend**:
  - Anzeigen einer Liste von Autos
  - Filterung nach Marke
  - Dynamisches Sortieren (z. B. nach Marke, Modell, PS)
  - Hinzufügen neuer Autos
  - Löschen von Autos
  - Paginierung
- **Backend**:
  - CRUD-Operationen (Create, Read, Delete)
  - Vorbefüllte Autodaten (Dodge Challenger)
  - RESTful API-Schnittstelle mit Endpunkten

---

## **Frontend: React**

Die Frontend-Komponente ist in React implementiert. Hier wird **State-Management**, **Hooks** (`useState`, `useEffect`, `useMemo`) und **fetch** für API-Kommunikation genutzt.

### **Codeübersicht**

#### **Wichtige Funktionen**
1. **Filterung der Autos nach Marke**
   ```javascript
   const filterCars = (cars, searchTerm) => {
       return cars.filter(car =>
           car.brand.toLowerCase().includes(searchTerm.toLowerCase())
       );
   };

Diese Funktion durchsucht die Liste der Autos und filtert sie basierend auf dem eingegebenen Suchbegriff.

2. **Dynamisches Sortieren**

```javascript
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

Sortieren nach Attribut (Marke, Model, Leistung) und Reihenfolge (aufsteigend/absteigend).

3. **Hinzufügen eines Autos**

```javascript
const handleAddCar = async (newCar, setCars, cars, setError) => {
    try {
        const response = await fetch("http://localhost:8080/cars", {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(newCar),
        });
        if (!response.ok) throw new Error(`Fehler: ${response.status}`);
        const addedCar = await response.json();
        const updatedCars = [...cars, addedCar];
        setCars(updatedCars);
    } catch (error) {
        setError(error.message);
    }
};
```

4. **Paginierung**

Die Autos werden pro Seite aufgeteilt:

```javascript
const paginatedCars = useMemo(() => {
    const indexOfLastCar = currentPage * carsPerPage;
    const indexOfFirstCar = indexOfLastCar - carsPerPage;
    return sortedCars.slice(indexOfFirstCar, indexOfLastCar);
}, [sortedCars, currentPage]);
```

## **Backend: Spring Boot**
Das Backend stellt eine RESTful API zur Verfügung und ist mit einer Repository-Schicht (Datenbank-Integration) verbunden.

**API-Endpunkte**
 
**GET /cars**
Liefert eine Liste aller Autos:

```java
@GetMapping("cars")
public List<Car> getCars() {
    return (List<Car>) carRepository.findAll();
}
```
**POST /cars**
Speichert ein neues Auto in der Datenbank:
```java
@PostMapping("cars")
public Car AddCar(@RequestBody Car car) {
    return carRepository.save(car);
}
```
**DELETE /cars/{id}**
Löscht ein Auto anhand seiner ID:

```java
@DeleteMapping("cars/{id}")
public void removeCar(@PathVariable int id) {
    if (carRepository.existsById(id)) {
        carRepository.deleteById(id);
    } else {
        throw new IllegalArgumentException("Car with ID " + id + " does not exist.");
    }
}
```
**GET /cars/{id}**
Liefert die Details eines spezifischen Autos:

```java
@GetMapping("cars/{id}")
public Car getACar(@PathVariable int id) {
    return new Car(id, "Ford", "Mustang", 450);
}
```