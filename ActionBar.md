# ActionBar

Este componete muestra una barra de acciones, comumente usado para colocar botones que emiten acciones globales y formulario para filtradao de información.

### Propiedades

Este componente no posee parametros o propeidades de entrada.

### Componentes Hijos

1. **ActionBarHeader:** Cabecera del barra de acción, aquí se debe colocar los botones de acción. Esté componete es obligatorio.
2. **ActionBarContent:** Es el coentenido de la barra de acciín, por lo gneral lleva un formulario para filtrar datos. Esté componete no es obligatorio.

*Nota: Esté complemente debe tener  un ActionHeaderBar*

### Ejemplos
    
```javascript
    import {
        ActionBar,
    } from 'react-ui-lite'

    const FilterPanel = () =>(<ActionBar></ActionBar>)

    export default FilterPanel