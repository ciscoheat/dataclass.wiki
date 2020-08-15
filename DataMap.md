Mapping data between objects can result in quite verbose code, even with Haxe's convenient [array comprehension](https://haxe.org/manual/lf-array-comprehension.html). DataMap is a small macro for cutting down on characters and making the data structure more obvious.

### With DataMap, you can alleviate this

```haxe
public function toCustomer(person : Person) : Customer {
    return new Customer({
        _id: person._id,
        name: '${person.firstName} ${person.lastName}',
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

### Into this

```haxe
import dataclass.DataMap.dataMap as dataMap;

public function toCustomer(person : Person) : Customer
    return dataMap(person, {
        id: Same,
        name: '${person.firstName} ${person.lastName}',
        programs: p -> {
            name: Same,
            supersets: for(s in p.sets) {
                id: Same,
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

## Installation

DataMap is a part of [DataClass](https://github.com/ciscoheat/dataclass). 

`haxelib install dataclass`, then put `-lib dataclass` in your `.hxml` file.

## Substitution rules

### "Same" keyword

The most obvious is that you can now use `Same` to refer to the field of the currently mapped variable.

```haxe
final customer : Customer = dataMap(person, {
    id: Same
});
```

Generates

```haxe
final customer = new Customer({
    id: person.id
});
```

For convenience, some variations of `Same` exists, for simplifying transformations:

* `SameString` -> `Std.string(Same)`
* `SameInt` -> `Std.parseInt(Same)`
* `SameFloat` -> `Std.parseFloat(Same)`
* `SameFloatToInt` -> `Std.int(Same)`

### Array comprehension, lambda version

At the beginning of a field, array comprehension is assumed when using a lambda expression. It will try to infer the type based on either a `new` expression or the type of the field, if available.

```haxe
final customer : Customer = dataMap(person, {
    programs: p -> {
        id: Same
    }
})
```

Will create the following code:

```haxe
final customer = {
    programs: [for(p in person.programs) new Customer({
        id: p.id
    })]
}
```

### Array comprehension, for loop

A "bare" for loop can also be used if the fields are named differently.

```haxe
final customer : Customer = dataMap(person, {
    programs: for(p in person.programs) {
        id: Same
    }
})
```

Transforms into the same as above.

### Array comprehension, keyValueIterator

When iterating on key-values, the value part of the for syntax is used for `Same` substitution:

```haxe
programs: for(key => program in person.programs) {
    id: Same
}
```

```haxe
programs: [for(key => program in person.programs) {
    id: program.id
}
```

## Autocompletion

Autocompletion cannot guess the inferred types, so for autocompletion, instantiation is suggested:

```haxe
programs: p -> {
    // Autocomplete won't work here
}

programs: p -> new Program({
    // But it will now
})
```

(Note that when using [structInit](https://code.haxe.org/category/beginner/declare-classes-with-structinit.html), autocompletion will work though.)
