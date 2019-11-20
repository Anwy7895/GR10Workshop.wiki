# Test baseret på vores kravspecifikation

**Krav F01 - Liste over bygninger**

I vores applikation, har vi muligheden for at hente listen over bygningerne i systemet ved hjælp af getBuildings metoden.

```java
public class BuildingAdmin {
    private HashMap<String, Building> buildings;
	
    ...

    public HashMap<String, Building> getBuildings() {
        return buildings;
    }	
}
```

**Krav F02 - Tilføjelse af bygning & krav F03 - fjernelse af bygning**

Ligesom set oppe over, har vi en HashMap af bygninger, så vi nemt kan både fjerne og tilføje bygninger fra og til HashMapen.

```java
public class BuildingAdmin {
    private HashMap<String, Building> buildings;
	
    ...

    public void addBuilding(Building building) {
        buildings.put(building.getName(), building);
    }
    
    public void removeBuilding(String name) {
        buildings.remove(name);
    }
}
```

**Krav F04 - Liste over sensorer og aktuatorer**

Vi har en HashMap over sensorer og aktuatorer. Vi kan tilgå disse ved hjælp af følgende getters inde i Building klassen.
```java
public class Building extends Unit {
    private HashMap<String, Sensor> sensors;
    private HashMap<String, Actuator> actuators;
	
    ...

    public HashMap<String, Sensor> getSensors() {
        return sensors;
    }
    
    public HashMap<String, Actuator> getActuators() {
        return actuators;
    }
}
```

**Krav F05 - Tilføjelse af sensor & krav F06 - fjernelse af sensor**

Derudover, kan vi også fjerne og tilføje sensor til bygningen.
```java
public class Building extends Unit {
    private HashMap<String, Sensor> sensors;
    private HashMap<String, Actuator> actuators;
	
    ...

    public void addSensor(Sensor sensor) {
        sensors.put(sensor.getName(), sensor);
    }
    
    public void removeSensor(String name) {
        sensors.remove(name);
    }
}
```

**Krav F07 - Tilføjelse af aktuator & krav F08 - fjernelse af aktuator**

Ligesom med sensorene, kan vi også fjerne og tilføje aktuatore.

```java
public class Building extends Unit {
    private HashMap<String, Sensor> sensors;
    private HashMap<String, Actuator> actuators;
	
    ...

    public void addActuator(Actuator actuator) {
        actuators.put(actuator.getName(), actuator);
    }
    
    public void removeActuator(String name) {
        actuators.remove(name);
    }
}
```

**Krav F09 - Hente typen af sensorer**

Inde i Sensor klassen, har vi en attribut ved navn type, der har typen String. Ved hjælp af Strings, kan vi klassificere hvilken type sensor, det er.

```java
public class Sensor extends Unit {
    protected String type;

    public Sensor(String name, int id, String type, double value) {
        super(name, id);
        this.type = type;
        this.value = value;
    }
    
    String getType() {
        return type;
    }

    ...
}
```

**Krav F10 - Hente værdi fra specifik sensor**

Sensor klassen har også en getValue metode, som bliver overskrevet af de klasser, som nedarver fra Sensor.

```java
public class Sensor extends Unit {
    protected double value;

    public Sensor(String name, int id, String type, double value) {
        super(name, id);
        this.type = type;
        this.value = value;
    }
    
    double getValue() {
        return value;
    }
    
    void setValue(double value) {
        this.value = value;
    }

    ...
}
```

**Krav F11 - Ændring af aktuatorværdi & krav F12 - hent aktuatorværdi**

```java
public class Actuator extends Unit {
    protected double value;
    
    public Actuator(String name, int id, double value) {
        super(name, id);
        this.value = value;
    }
    
    void setValue(double value) {
        this.value = value;
    }
    
    double getValue() {
        return value;
    }

    ...
}
```
