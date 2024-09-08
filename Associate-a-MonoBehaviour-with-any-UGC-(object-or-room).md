Añadir un MonoBehaviour a cualquier UGC nos permite elevar a un nuevo nivel la funcionalidad de nuestro objeto, permitiéndonos interacciones con el escenario o con las API's de WIGUx

Los MonoBehaviour que has generado se encuentran dentro de un fichero de ensambladdo (.dll), que ha de copiarse a la carpeta de WIGUx\modules para que WIGUx los cargue en su inicialización. 

Pero esto no es suficiente, ahora WIGUx necesita saber a qué UGC's (objetos o rooms) quieres asociar estos MonoBehaviour que hayas creado en  algún module con uno o varios UGC, necesitaremos hacer uso del Content Manager.

1. Open the WIGUx.Manager.exe located in the Content Manager folder.

<img width="279" alt="image" src="https://github.com/user-attachments/assets/5639c572-392d-4116-ab89-0ef51d8748db">

2. Search your favorite UGC, right click and press "Add UGC to Modules" 
<img width="469" alt="image" src="https://github.com/user-attachments/assets/92d2519a-a620-4c2c-b94f-e1e8dd0f25f3">

2. In the Toolbar click Configuration button
<img width="318" alt="image" src="https://github.com/user-attachments/assets/28762574-c975-4103-86e2-e7c401b125ca">

NOTE: If your UGC is not in the list you can open your UGC Folder in Explorer and drag the UGC file into the UGC list in the Modules section

3. Select your UGC
<img width="574" alt="image" src="https://github.com/user-attachments/assets/13082c29-9fc0-486f-9fe4-7146006098f0">

4. Click 'Add module to UGC'

<img width="464" alt="image" src="https://github.com/user-attachments/assets/523648d5-ae7d-4ac9-b6d3-23c1f48a56e7">

5. Select your MonoBehaviour created
 
<img width="556" alt="image" src="https://github.com/user-attachments/assets/e0c934f0-971d-4bba-8f22-6fb9f704904f">

6. Click save and we are ready to go!
