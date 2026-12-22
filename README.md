# Amigo invisible

App para organizar el amigo invisible (Secret Santa) a distancia.

1. El organizador apunta a los participantes, las parejas que no se tocan, el presupuesto y la fecha.
2. Pulsa «Hacer el sorteo».
3. Envía a cada persona su enlace personal (por WhatsApp o copiando el mensaje).
4. Cada uno abre su enlace en su celular y descubre a quién le regala.

Lo que le tocó a cada persona va cifrado dentro de su enlace, así que no depende de ninguna base de datos. La lista del organizador se guarda en su navegador.

Es una sola página (`index.html`) sin dependencias; se publica con GitHub Pages.

## Aviso de «ya lo vio» (opcional, con Firebase)

Si se completan `apiKey` y `projectId` en la constante `FIREBASE` de `index.html`, cuando alguien abre su regalo se guarda en Firestore solo su nombre y la hora (nunca a quién le toca), y el organizador ve «✓ Ya lo vio».

Reglas de Firestore:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /sorteos/{sid}/vistos/{tok} {
      allow read: if true;
      allow create, update: if request.resource.data.keys().hasOnly(['g','t'])
        && request.resource.data.g is string && request.resource.data.g.size() <= 40;
    }
  }
}
```
