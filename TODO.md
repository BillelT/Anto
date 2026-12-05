# TODO

## Changer la couleur de la guitare

Statut : à reprendre. Le début de la fonctionnalité existe déjà, il manque la partie 3D.

### Ce qui est en place
- `src/components/Discover/Discover.jsx` : trois pastilles de couleur (noir, bleu, blanc) avec `data-index` 0, 1 et 2.
- `src/pages/index.jsx` : l'état `guitarColorIndex` et le gestionnaire `handleGuitarColorIndex`, qui stocke l'index au clic.
- `src/pages/index.jsx` puis `src/experience/Experience.jsx` : l'index est transmis en prop jusqu'au composant `Guitar`.

### Ce qui manque
- `src/experience/world/Guitar.jsx` : la prop `guitarColorIndex` n'est plus reçue (retirée pour le lint). La remettre dans la signature : `Guitar({ guitarColorIndex, isAnimationEnded })`.
- Le code de la première tentative est conservé en commentaire dans ce fichier (matériaux or, argent, noir, bleu, blanc, puis un `useEffect` qui remplace le matériau du corps de la guitare).
- La pastille active ne change pas visuellement (la classe `active` est fixée sur la pastille noire).

### Pistes pour réussir cette fois
- Ne pas viser les matériaux par position (`scene.children[0].children[0]`). Un changement dans le modèle `.glb` casse tout. Utiliser `const { nodes, materials } = useGLTF(...)` et cibler un matériau par son nom, ou parcourir la scène avec `scene.traverse` et filtrer sur `child.material.name`.
- Ne pas cloner les matériaux à chaque rendu. Les créer une fois (`useMemo`) ou modifier directement `material.color` dans un `useEffect` qui dépend de l'index.
- `useGLTF` met le modèle en cache : modifier un matériau modifie toutes les instances. Cloner le matériau une seule fois si besoin.
- `e.target.dataset.index` est une chaîne de caractères ("1"), pas un nombre. Convertir avec `Number(...)` dans `handleGuitarColorIndex`, puis comparer avec `===`.
- Pour une transition douce, animer la couleur avec GSAP (`gsap.to(material.color, { r, g, b, duration })`) plutôt que de remplacer le matériau d'un coup.
- Mettre à jour la classe `active` de la pastille choisie.
- Vérifier les noms de matériaux du modèle `public/experience/models/Guitarr.glb` (outil en ligne gltf.report ou `console.log(materials)`).

## Autres idées
- Ajouter une seconde page si le site s'agrandit. `react-router-dom` a été retiré parce qu'il n'y a qu'une page : le réinstaller à ce moment-là.
- Outil de debug 3D : `leva` et `r3f-perf` ont été retirés (code commenté et jamais utilisé). Les réinstaller si besoin de régler la caméra ou de mesurer les performances.
- Remplacer `THREE.Clock` par `THREE.Timer` quand `@react-three/fiber` le fera (avertissement de dépréciation en console, aucun impact aujourd'hui).
