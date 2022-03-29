# Sauvegarder une note

## Stockage

La variable Note, stockée dans les variables weeks et years, en attendant de pouvoir les mettre en base de données.  

## Format

On a modifié le type Note de `weekSlice.ts` pour récupérer la valeur `joy` et le contenu `content` que l'utilisateur écrit.  
Pour éviter de recréer le type Note, on l'importe dans `yearSlice.ts`.  

`/src/core/Store/weeksSlice.ts`
```ts
export type Note = {
  date: number;
  content: string;
  joy: number;
};
```
`/src/core/Store/yearsSlice.ts`
```ts
import { Note } from "./weeksSlice";
...
export type Year = {
  age: number;
  date: number;
  joy: number;
  notes: Note[];
};
```