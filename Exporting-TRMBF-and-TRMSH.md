Once you imported your Pokémon Model and made edits on the meshes we will select all the meshes 

https://github.com/user-attachments/assets/4f730693-6ce0-43d7-b51f-bd6ad52a39e4

Then you will go to the **TRMSH/TRMBF Exporter** Panel and you will select on TRSKL File the original model TRSKL.

Once you filled the information click **Export TRMSH & TRMBF** and select again the original model trskl. Then you will notice you have now exported the model.trmsh and model.trmbf

https://github.com/user-attachments/assets/9dd82cf1-d604-4ea1-b922-e2b7d02858a3

Now you can test your models in the game or if you wanna check in blender before anything feel free to test there.

Here's a video where I open the exported model to see if it worked and test if animations making sure the rig is working.

https://github.com/user-attachments/assets/4011da7d-716c-4d6a-b9ab-0395d24c4ac7

===========================================================
If you are exporting a model that uses 2 TRSKL Example a player model or a npc model you will need 2 trskl to be loaded this is where `Use Base TRSKL` enters.

You will enable that box then below that check you will search for the base trskl the model uses, example if its a player base model we will look for `p0_base.trskl` and in the `TRSKL File` we will input the original model trskl, if its a hairstyle then the hair trskl goes there. and we do the same steps as we did with the Eevee.