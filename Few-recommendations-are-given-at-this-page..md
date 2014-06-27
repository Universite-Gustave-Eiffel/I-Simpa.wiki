## **Recommendations to import a 3D scene in I-Simpa**

I-Simpa is very sensitive to the quality of 3D files. It will not accept a 'bad' geometry, with faces intersections, holes between faces… (in fact, the model will be imported, but some codes like SPPS will not be functional).

I recommend that users try to export their model in I-Simpa during the different steps of the model building:

1. **start to built your 3D model** with your CAD software (the main close surface of the model);
2. **export the model** in a 3DS file with your CAD software;
3. **import the 3D model** within I-Simpa;
4. **generate a meshing** by clicking on the 'Meshing' button on the icon toolbar: this will verify that your model is correctly built;
5. if user can see the mesh inside the model, it means that the model is correct for I-Simpa and that the calculation with SPPS will be functional;
    a. if the model is not correct, return to the CAD software and try to see what is the problem (the problem is due to something in the last step of the built of the 3D model);
    b. if the model is correct, return to your CAD software (step 0) and continue your 3D modelling, by adding objects, faces… Then, continue following the same procedure

info At the importation step, I-Simpa can correct some errors. During importation check the 'Repair model' [option](https://github.com/Ifsttar/I-Simpa/wiki/Import-options)(if not already done). If you still have trouble during importation, you can also create an approximate model by using the [option](https://github.com/Ifsttar/I-Simpa/wiki/Import-options)'Average model remesh'. It will create a simple (or simplified) model…

tip Note that, when creating a 3D model for acoustic calculations, it is not necessary to create a very complex 3D model with too many faces. You will have better results with the simple shape of your 3D model, and by adjusting correctly all acoustical characteristics of the material on the face. Make simple…
