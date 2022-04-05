# Sauvegarder une note

## Stockage

Lors du clique sur le bouton upload, qui fait appel à un setter qui stocke le fichier dans une variable nommé "image" . 
Lorsque la base de données sera mise en place, on stockera les données de la variable dans la base.

## Format


```ts

const [image, setImage] = useState<Object>();

[...]

onChange={(event: React.ChangeEvent<HTMLInputElement>) => {
                  if (event.target.files){
                    console.log(typeof(event.target.files[0]), event.target.files[0] );
                    setImage(event.target.files[0])
                  }
         }}
```
