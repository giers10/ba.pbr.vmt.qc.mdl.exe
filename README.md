# BATools  
This tool is a pipeline to convert at least one .smd and a texture to a .mdl with PBR shading in our Source Engine.  
  
  
https://drive.google.com/file/d/1ZGBM91BZ9_sLs7RUB8Q5wEoI34QwgFm0/view  
  
  
It's very beta. Here's what it does:  
- Wrap VTFCmd to generate .vmt material files and .vtf textures from images  
- Create PBR texture map from metallic, roughness, ao  
- Generate .qc files  
- Wrap studiomdl to compile   
  
The program takes the user through 12 steps:  
1. input Metallic map file (optional)  
2. input Roughness map file (optional)  
3. input AO map file (optional)  
4. generating PBR .vtf .vmt (optional)  
5. Albedo map file (optional)  
6. Normal map file (optional)  
7. Height map file( optional)  
  
As of beta this tool needs at least one texture to go on with compiling. s2c  
  
8. $body .smd file  
9. $sequence idle .smd file (optional)  
10. $collisionbox .smd  file (optional)  
11. $surfaceprop text input (optional)  
12. $staticprop (optional)  
13. Compile  
  
After you launch the program type in the models / materials name you want to generate. Drag and drop texture map images onto it, it will create two folders named "models" and "materials" with the subfolder "pbr" each, in the same folder as the image file. It converts the image to material + texture and moves them into \materials\pbr\<name>.
Give it a Metallic, Roughness, and / or AO map to wrap them into one texture for pbr. It then asks for albedo, normal and height map, you can skip every step.
Second part of the program handles.smd files to generate .qc and then compile these, properly linked to the textures, into .mdl. It will automatically set the same as $body as $sequence if you only want to use one .smd or so.
