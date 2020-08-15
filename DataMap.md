Mapping data between objects can result in quite verbose code, even with Haxe's convenient [array comprehension](https://haxe.org/manual/lf-array-comprehension.html). DataMap is a small macro for cutting down on characters and making the data structure more obvious.

## With DataMap, you can alleviate this

```haxe
public function toCustomer(person : Person) : Customer {
    return new Customer({
        _id: person._id,
        name: person.name,
        programs: [for(p in person.programs) new Program({
            name: p.name,
            supersets: [for(s in p.sets) new SuperSet({
                _id: s._id,
                reps: Std.parseInt(s.reps),
                exercises: [for(e in s.exercises) new Exercise({
                    sets: Std.parseInt(e.sets),
                    reps: e.reps,
                    extrainfo: e.extrainfo,
                    exerciseTemplateId: e.exerciseTemplateId
                })]
            })]
        })]
    });
}
```

## Into this

```haxe
import dataclass.DataMap.dataMap as dataMap;

public function toCustomer(person : Person) : Customer
    return dataMap(person, {
        _id: Same,
        name: Same,
        programs: p -> {
            name: Same,
            supersets: (s, sets) -> {
                _id: Same,
                reps: SameInt,
                exercises: e -> {
                    sets: SameInt,
                    reps: Same,
                    extrainfo: Same,
                    exerciseTemplateId: Same
                }
            }
        }
    });
```

