# Unity Project Setup for UGC and EmuVR

This guide provides instructions on setting up a Unity project for creating UGC (User-Generated Content) compatible with EmuVR and using the EmuVR Scripter tool.

## Table of Contents
- [Creating a New Unity Project](#creating-a-new-unity-project)
- [Setting Up the Scene](#setting-up-the-scene)
- [Creating Materials](#creating-materials)
- [Adding a Capsule Object](#adding-a-capsule-object)
- [Adding a Script](#adding-a-script)
- [Exporting UGC](#exporting-ugc)
- [Using the EmuVR Scripter](#using-the-emuvr-scripter)
- [Final Step with WIGUx Manager](#final-step-with-wigux-manager)

---

## Creating a New Unity Project

1. Open Unity and create a new project using **Unity editor version 2018.4.12f1**.
![27](https://github.com/user-attachments/assets/9b2e66ab-5f20-4d02-9aba-c9706c764c47)

2. In your project, go to:  
   `Assets -> Import Package -> Custom Package...`
<img width="773" alt="image" src="https://github.com/user-attachments/assets/d350e9c8-681a-4e47-bb2f-193255cb2d63">

3. Select the `UGC_Kit_0.12` package from your download location.
<img width="295" alt="image" src="https://github.com/user-attachments/assets/82025c92-ec04-4ff5-8d3c-d99faca547df">

4. With everything selected by default, click on `[Import]`.
<img width="731" alt="image" src="https://github.com/user-attachments/assets/0a5abd37-36b1-444e-8683-deae9dcc9987">

5. After the import, the `UGC KIT` folder (and possibly other folders) will appear in your project.  
   **Do not edit anything inside the UGC KIT folder** or its contents.
<img width="664" alt="image" src="https://github.com/user-attachments/assets/a15d03eb-1658-4eb6-b279-7fd0c56dfa16">

6. Save the project:  
   `File -> Save` and then `File -> Save Project`.  
   **Tip:** Save regularly to avoid losing changes.

<img width="488" alt="image" src="https://github.com/user-attachments/assets/d9106f47-1757-435d-b3e7-14e414e5f7cd">

---

## Setting Up the Scene

1. In the hierarchy, right-click on `SampleScene -> GameObject -> 3D Object -> Plane` to add a plane.

<img width="763" alt="image" src="https://github.com/user-attachments/assets/7b6d3a6c-dd1a-4454-8857-808026dc415f">

2. This plane will serve as the floor for testing, so objects don't fall endlessly.
3. **Note:** This plane will not be exported as UGC.

---

## Creating Materials

1. Go to `Assets -> Create -> Material` and create two materials.
<img width="765" alt="image" src="https://github.com/user-attachments/assets/e8728227-1f34-4e62-bc91-4c304ee1a09a">

2. Rename the materials with descriptive names:
   - Example: `Floor` for the plane.
   - Example: `CuboLoco` for an object to be added later.

<img width="765" alt="image" src="https://github.com/user-attachments/assets/0ba1c2c9-537b-4375-bb2f-dcd9f93b8764">

3. To customize a material:
   - Select the material and click the white color box in the Inspector.

<img width="761" alt="image" src="https://github.com/user-attachments/assets/c3d480da-357f-414c-b53b-1e56610cb47a">

   - Choose a color, and the material will update in the scene.

<img width="290" alt="image" src="https://github.com/user-attachments/assets/57b52916-7488-46fa-bc77-426a11ec4ce0">

4. Repeat the process for the second material.

<img width="374" alt="image" src="https://github.com/user-attachments/assets/47c9ef77-b87e-4faa-9873-969b689eaff2">

5. Drag the `Floor` material onto the plane in the scene to apply the color.  
   The plane’s color will change, and the material will appear in the Inspector.

<img width="762" alt="image" src="https://github.com/user-attachments/assets/bb454e20-c6c4-4aca-9bcc-6729716ea1dd">
<img width="599" alt="image" src="https://github.com/user-attachments/assets/8d136b16-fb06-4e65-b2be-0b3e3b840a39">

---

## Adding a Capsule Object

1. In the hierarchy, right-click:  
   `GameObject -> 3D Object -> Capsule`.

<img width="573" alt="image" src="https://github.com/user-attachments/assets/c796d1b3-39a1-4601-8f3d-4decf86f53e0">

2. Adjust the scale and position to fit the scene.

<img width="573" alt="image" src="https://github.com/user-attachments/assets/90ed7e01-e82e-4309-8c6f-9d9385211b0c">

3. Apply the `CuboLoco` material to the capsule the same way you did for the plane.

<img width="160" alt="image" src="https://github.com/user-attachments/assets/b5af0ded-cda0-430b-b6b7-03ce02ac22c7">

---

## Adding a Script

1. Select the capsule and click on `[Add Component]`.
2. Search for `UGC Info` and add it. This will:

<img width="407" alt="image" src="https://github.com/user-attachments/assets/c2b2c317-2450-4f88-a7c7-1bdc4102ec12">

   - Add a `RigidBody` component, allowing the object to interact with physics.

<img width="363" alt="image" src="https://github.com/user-attachments/assets/fdada3bd-148a-40dc-8f70-4e83e97c10bc">

3. Press `PLAY` to test:
![image](https://github.com/user-attachments/assets/1fcfb55c-a60f-4f51-8859-c17d589b4979)

We see that the object falls to the ground (thanks to the newly added RigidBody) and is stopped by our ground plane.

Now, we edit the top 3 fields:
Click on **Create prefab asset**.

![image](https://github.com/user-attachments/assets/209bd9d8-e413-4a73-96ac-748a1a739ebc)

Then, choose the folder where we want to export the UGC.

![image](https://github.com/user-attachments/assets/08390ade-4c03-4827-9546-e6410550024f)
![image](https://github.com/user-attachments/assets/8fe49017-d514-40ca-8476-1a07f819189e)

We highly recommend using `C:\EmuVR\Custom\UGC\` (or wherever your installation is located).

![image](https://github.com/user-attachments/assets/eefec221-0914-47c4-9062-7d507f3eecec)

Now, click "Export UGC" and your UGC will be created with the name you gave it (e.g., Cucumber) along with an additional value (_5c751a26).

We shouldn’t make any changes.

![image](https://github.com/user-attachments/assets/9aac7526-6958-4687-ac17-c9f0d438617a)

If we now open EmuVR on our headset, we will see a nice green cucumber available to select in our room.

![image](https://github.com/user-attachments/assets/c03045dd-bab7-4c90-9b17-2c38ffb710ce)

### Creating a New Script

Now let's get to the interesting part, the scripts, which broadly speaking are what gives life to the objects.

Suppose we want to make this cucumber change color every second...

1. Select the capsule and click `[Add Component]`.
2. In the search box, type the script name (e.g., `CambiaColor`). Since it doesn't exist, Unity will prompt you to create a new script.

![image](https://github.com/user-attachments/assets/8c542874-def9-4930-a1ee-775e38e11650)

3. Click `New Script`, then `Create and Add`.

![image](https://github.com/user-attachments/assets/5ad89912-6080-46d3-a3ad-36be96682c9a)

4. The script will be added to the Inspector, and a new file will be created in the `Assets` folder.

![image](https://github.com/user-attachments/assets/82500f31-d872-4ff1-9a9d-d0117385e69d)
![image](https://github.com/user-attachments/assets/b5ae6ebe-82ef-489b-898e-cd7fdc99fea7)

5. Double click on the script to open it and edit it (recommended with Visual Studio) and this is the structure of the newly created script:

### Editing the Script

1. Double-click the script to open it in Visual Studio. The initial structure of the script will be:

```csharp
using System.Collections;
using UnityEngine;

public class CambiaColor : MonoBehaviour
{
    // Reference to the Renderer of the object to change the color
    private Renderer objectRenderer;

    // Start is called before the first frame update
    void Start()
    {
        // Gets the Renderer of the object
        objectRenderer = GetComponent<Renderer>();

        // Start the coroutine that changes the color
        StartCoroutine(ChangeColorEverySecond());
    }

    // Coroutine that changes the color once every second
    IEnumerator ChangeColorEverySecond()
    {
        while (true) // Infinite loop to change color continuously
        {
            // Wait 1 second
            yield return new WaitForSeconds(1f);

            // Generate a random color
            Color newColor = new Color(Random.value, Random.value, Random.value);

            // Assign the new color to the object's material
            objectRenderer.material.color = newColor;
        }
    }
}
```

## Testing the Script in Unity

Once we save the changes to our code and press `PLAY` in Unity, we can observe that the script works perfectly, and the object's color changes every second.

---

## Porting the code to WIGUx

Ahora tenemos nuestro código funcionando en Unity, pero este proyecto no es compatible con WIGUx, para facilitar el proceso hemos creado una herramienta que utilizará el script que hayamos creado y generará un ensamblado (.dll) en la carpeta de EMUVR\WIGUx\modules que WIGUx sabrá interpretar en la carga inicial.

It’s important to understand that this method has a significant advantage in its ease of testing, as it works just like developing a game directly in Unity. However, the downside is that you won’t have access to EmuVR or WIGUx APIs, which could be a limitation in more advanced module scenarios. If this applies to your case, we recommend checking out the section on **Building with Visual Studio**.

Additionally, note that before generating the UGC, you must remove any custom scripts associated with it. Including scripts will cause the UGC to malfunction and fail to load properly in EmuVR.

### Next Step: Removing the Script

Once you've tested the script and confirmed that it works:

1. Right-click on the "Change Color (Script)" component in the Inspector.
2. Select `Remove Component`. This ensures that the UGC will be exportable without any issues.
   
   **Note:** Although the script is removed from the object (e.g., the cucumber), the file `CambiaColor.cs` will still exist in your `Assets` folder for future use.

---

## Using the EmuVR Scripter Tool

### Setup

1. Extract the **EmuVR Scripter** tool to any location on your computer.
2. Run `EmuVR_Scripter.exe`.

### Steps in EmuVR Scripter

From left to right, follow these steps by clicking on each button:

1. **Select Unity Script:**  
   - Navigate to your Unity project folder and choose the script you created (e.g., `CambiaColor.cs`).
   
2. **Select UGC Object:**  
   - Choose the UGC object you previously exported (e.g., the cucumber).

3. **Generate EmuVR Script:**  
   - This will convert the Unity script into a format compatible with EmuVR. However, this script alone is not enough for EmuVR yet.

4. **Generate DLL:**  
   - This step compiles the script from the previous step, mixes it with other required files, and generates a descriptive `.dll` file (e.g., `Pepino_CambiaColor.dll`).
   - The `.dll` file will be exported to the **WIGUx Modules** folder. The name of the file helps identify which object the script is associated with and its functionality.

---

### Important Note:
While scripts can usually be associated with different objects, it is clearer to generate a separate DLL for each script when managing multiple objects. This helps in maintaining a clear structure when handling multiple scripts and UGC items.

---

## Final Step with WIGUx Manager

1. Open the `WIGUx.Manager.exe` located in the **Content Manager** folder.
2. In the manager, you'll see all the UGC objects you’ve exported (or that were pre-installed).
3. Click on the gear icon (configuration) to open the settings window.
   
   - If your object (e.g., the cucumber) is not listed, navigate to the folder where it's stored and drag it into the UGC box.

4. Once the object appears, select it and click `[Add Module to UGC]`.

   - A list of modules will appear. Select the one you just generated, which will have a descriptive name like `WIGU.ModulesPepino.CambiaColor`.
   - Click `OK`.

5. Finally, click `[Save Configuration]` and close the Content Manager.

---

## Enjoy Your Creation in EmuVR

Now, open EmuVR and enjoy your custom object (like your disco cucumber) with the custom script applied! The object should now function according to the script you created.

---

## Notes:
- Start with simple scripts to get comfortable with the process.
- Some features that are simple in Unity (like referencing objects directly from the editor) may not yet be fully supported in EmuVR.
- If you have any questions, don’t hesitate to ask on the project’s Telegram group for more help.
