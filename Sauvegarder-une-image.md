# Sauvegarder une note

## Stockage

On stocke l'image dans une variable. Lorsque la base de données sera mise en place, on stockera les données de la variable dans la base.

## Format

On crée un nouveau slice imageUploadSlice.ts pour manipuler notre image:
```ts
const imgUploadSlice = createSlice({
  name: "imgFile",
  initialState,
  reducers: {
    setImg: (state, { payload }: { payload: string }) => {
      state.img = payload;
    },
  },
});
```
Puis à chaque click sur le bouton Upload. On fait appel à notre setter qui stockera les données de l'image dans notre variable