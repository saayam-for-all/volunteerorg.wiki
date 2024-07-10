The steps to install GraalVM:

1. We need to have SDKMAN to know about the supported GraalVM version

![image](https://github.com/saayam-for-all/volunteerorg/assets/145872314/f844cedc-fcc7-40a2-842f-50aea9e87e59)

2. Install the required GraalVM zip file and set up the environment variable as shown below.

![image](https://github.com/saayam-for-all/volunteerorg/assets/145872314/7769c0a3-c02d-492d-9a07-a49f973aacc7)

Also, set up the PATH variable till the bin path of GraalVM.

3. Verify the GraalVM is working. 

![image](https://github.com/saayam-for-all/volunteerorg/assets/145872314/03dabd12-26b2-40b8-b38d-d3903fd5f18c)

4. once this is working. There should be native-image bat file in the graalVM bin path. 

![image](https://github.com/saayam-for-all/volunteerorg/assets/145872314/c9d50524-9a4b-4be8-8ab9-deca7251ebf1)

5. Now, Choose a SpringBoot project, execute the below Command( either in a terminal  or X64Native Tools Command Prompt)

./mvnw clean package -Pnative

it should create a GraalVM native image.


 