# Particularité de JSweet

## Introspection

1. Il n'y a pas d'objet `Class<?>` pour les interfaces
    * une interface est stoquée comme un chaîne
1. `getClass().getInterfaces()` est «plat»: ça contient les interfaces et les super-interfaces


## Les `M̀ap`

1. Un `Map<String, ?>` est transpilé vers un objet JSON `{}`
    * le `put("a",val)` est `map["a"] = val`

1. Un `M̀ap<Object, ?>` est aussi transpilé vers un objet JSON `{}`
    * mais au moment de faire un `put`, JSweet insère un `map.entries` (un *entrySet*) et c'est dans `m.entries` que le put est fait

1. Ce qui veut dire qu'un `Map` vide a aucune information de type
    * et l'attribut ou le *getter* non plus
     
