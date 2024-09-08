Adding a **MonoBehaviour** to any UGC allows you to enhance the functionality of your object, enabling interactions with the environment or the WIGUx APIs.

The MonoBehaviours you generate are contained within an assembly file (`.dll`), which must be copied to the `WIGUx\modules` folder for WIGUx to load them during initialization.

However, this alone is not enough. WIGUx needs to know which UGCs (objects or rooms) you want to associate with the MonoBehaviours you've created. To associate a module with one or more UGCs, you'll need to use the **Content Manager**.

1. Open the WIGUx.Manager.exe located in the Content Manager folder.

<img width="279" alt="image" src="https://github.com/user-attachments/assets/5639c572-392d-4116-ab89-0ef51d8748db">

2. Search your favorite UGC, right click and press "Add UGC to Modules" 
<img width="469" alt="image" src="https://github.com/user-attachments/assets/92d2519a-a620-4c2c-b94f-e1e8dd0f25f3">

3. In the Toolbar click Configuration button
<img width="318" alt="image" src="https://github.com/user-attachments/assets/28762574-c975-4103-86e2-e7c401b125ca">

4. Select your UGC
<img width="574" alt="image" src="https://github.com/user-attachments/assets/13082c29-9fc0-486f-9fe4-7146006098f0">

**NOTE: If your UGC is not in the list you can open your UGC Folder in Explorer and drag the UGC file into the UGC list in the Modules section**

5. Click 'Add module to UGC'

<img width="464" alt="image" src="https://github.com/user-attachments/assets/523648d5-ae7d-4ac9-b6d3-23c1f48a56e7">

6. Select your MonoBehaviour created
 
<img width="556" alt="image" src="https://github.com/user-attachments/assets/e0c934f0-971d-4bba-8f22-6fb9f704904f">

7. Click save and we are ready to go!

<img width="525" alt="image" src="https://github.com/user-attachments/assets/fc1ceb56-54f4-4d84-8e44-e63cf38fb44f">
