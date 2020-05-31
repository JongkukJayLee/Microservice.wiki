



Lecture: 
https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/open-source-tool-installation?u=2169170

Download: 
https://github.com/Swagger-api

(1) Go to Swagger-ui, Swagger-editor --> Go to "release" --> download zip files

(2) Extract zips

(3) install node.js

(4) install web server: npm install -g http-server

(5) cd Swagger-editor 

(6) npm install

(7) cd ../

(8) run web server: http-server swagger-editor -a 127.0.0.1 -p 8080

(9) Open swagger-editor http://localhost:8080

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw1.jpg)

(10) open another cmd

(11) cd code_workspace

(12) RUN swagger ui: http-server swagger-ui -a 127.0.0.1 -p 8081

(13) Open swagger-ui

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw2.jpg)

3. Build Simple API

``` yaml
openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product:
    get:
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                type: array
                items:
                  properties:
                    id:
                      type: integer
                      example: 400
                    name:
                      type: string
                      example: Lemon Water

```

Shows:

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw3.jpg)

**# Definition API**

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw4.jpg)

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw5.jpg)

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw6.jpg)

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw7.jpg)

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw8.jpg)

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw9.jpg)

Read OpenAPI specification

(1) Go to https://github.com/OAI

(2) Go to versons --> go to latest version

(3) Look through it, especially schema part!

refer: https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/defining-apis?u=2169170

Paths with query parameters

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/paths-with-query-parameters?u=2169170

``` yaml
openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product:
    get:
      parameters: # this is an example of how to use parameters in openAPI
        - in: query
          name: pageNumber
          description: Page number to return
          required: false
          schema:
            type: integer
            example: 1
        - in: query
          name: pageSize
          description: Number of results in the page
          required: false
          schema:
            type: integer
            example: 10
            maximum: 100
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                type: array
                items:
                  properties:
                    id:
                      type: integer
                      example: 400
                    name:
                      type: string
                      example: Lemon Water
```

Template parameters in paths

Template parameters == path variables

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/template-parameters-in-paths?u=2169170

``` yaml
openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product/{productId}:
    get:
      # this is a example of path variables (template parameters)
      parameters: 
        - in: path
          name: productId
          required: true
          schema:
            type: integer
            example: 12345
        - in: header # cookie information
          name: customer-security-header
          required: false
          schema:
            type: integer
            example: 12312-323423-2323
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                type: object # it will return object data type like json
                properties:
                  id:
                    type: integer
                    example: 400
                  name:
                    type: string
                    example: Lemon Water 
```

Building posts with request bodies

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/building-posts-with-request-bodies?u=2169170

``` yaml
openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product:
    post:
      description: Add a product to the catalog
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                id:
                  type: integer
                  example: 400
                name:
                  type: string
                  example: Lemon Water
      responses:
        200:
          description: The product has been created.
```

Achieving reusability with components

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/achieving-reusability-with-components?u=2169170

``` yaml
openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product/{productId}:
    get:
      parameters: 
        - in: path
          name: productId
          required: true
          schema:
            type: integer
            example: 12345
        - in: header
          name: customer-security-header
          required: false
          schema:
            type: integer
            example: 12312-323423-2323
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'   # this is the component consuming part     
  /product:
    post:
      description: Add a product to the catalog
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Product' # this is the component consuming part
      responses:
        200:
          description: The product has been created.
    get:
      parameters: 
        - in: query
          name: pageNumber
          description: Page number to return
          required: false
          schema:
            type: integer
            example: 1
        - in: query
          name: pageSize
          description: Number of results in the page
          required: false
          schema:
            type: integer
            example: 10
            maximum: 100
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product' # this is the component consuming part

# this is the component definition part for re-usability
components:
  schemas:
    Product:
      type: object
      required: 
        - name
      properties:
        id:
          type: integer
          example: 400
        name:
          type: string
          example: Lemon Water
        description:
          type: string
          example: Lemon Water
        image_title:
          type: string
          example: mineral-water-lemon-lime
        image:
          type: string
          example: https://hplussport.com/images/1234
```

Response objects

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/response-objects?u=2169170

``` yaml
openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product/{productId}:
    get:
      parameters: 
        - in: path
          name: productId
          required: true
          schema:
            type: integer
            example: 12345
        - in: header
          name: customer-security-header
          required: false
          schema:
            type: integer
            example: 12312-323423-2323
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'
        500:
          $ref: '#/components/responses/500ApiError'
  /product:
    post:
      description: Add a product to the catalog
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Product'
      responses:
        200:
          description: The product has been created.
        500:
          $ref: '#/components/responses/500ApiError'
    get:
      parameters: 
        - in: query
          name: pageNumber
          description: Page number to return
          required: false
          schema:
            type: integer
            example: 1
        - in: query
          name: pageSize
          description: Number of results in the page
          required: false
          schema:
            type: integer
            example: 10
            maximum: 100
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product'
        500:
          $ref: '#/components/responses/500ApiError'
components:
  schemas:
    Product:
      type: object
      required: 
        - name
      properties:
        id:
          type: integer
          example: 400
        name:
          type: string
          example: Lemon Water
        description:
          type: string
          example: Lemon Water
        image_title:
          type: string
          example: mineral-water-lemon-lime
        image:
          type: string
          example: https://hplussport.com/images/1234
  responses:
    500ApiError:
      description: This is an unexpected error
      content:
        application/json:
          schema:
            type: object
            properties:
              statusCode:
                type: string
                example: 500
              message:
                type: string
                example: This is an error
```
Reusing parameters

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/reusing-parameters?u=2169170

``` yaml
openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product/{productId}:
    get:
      parameters: 
        - in: path
          name: productId
          required: true
          schema:
            type: integer
            example: 12345
        - in: header
          name: customer-security-header
          required: false
          schema:
            type: integer
            example: 12312-323423-2323
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'
        500:
          $ref: '#/components/responses/500ApiError'
  /product:
    post:
      description: Add a product to the catalog
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Product'
      responses:
        200:
          description: The product has been created.
        500:
          $ref: '#/components/responses/500ApiError'
    get:
      parameters:
      #####################################
      # consuming reuse parameters 
        - $ref: '#/components/parameters/PageNumber'
        - $ref: '#/components/parameters/PageSize'
      #####################################
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product'
        500:
          $ref: '#/components/responses/500ApiError'
components:
  #####################################
  # Define Reuse parameter
  parameters:
    PageNumber:
      in: query
      name: pageNumber
      description: Page number to return
      required: false
      schema:
        type: integer
        example: 1
    PageSize:
      in: query
      name: pageSize
      description: Number of results in the page
      required: false
      schema:
        type: integer
        example: 10
        maximum: 100    
  #####################################

  schemas:
    Product:
      type: object
      required: 
        - name
      properties:
        id:
          type: integer
          example: 400
        name:
          type: string
          example: Lemon Water
        description:
          type: string
          example: Lemon Water
        image_title:
          type: string
          example: mineral-water-lemon-lime
        image:
          type: string
          example: https://hplussport.com/images/1234
  responses:
    500ApiError:
      description: This is an unexpected error
      content:
        application/json:
          schema:
            type: object
            properties:
              statusCode:
                type: string
                example: 500
              message:
                type: string
                example: This is an error
```

Content negotiation

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/content-negotiation?u=2169170

``` yaml

      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            # Be able to define multiple content types
            # The multiple types can be selected in UI
            application/json:
              schema:
                $ref: '#/components/schemas/Product'
            application/xml:
              schema:
                $ref: '#/components/schemas/Product'

```

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw10.jpg)

Here, the last output of open API yaml file:

``` yaml

openapi: 3.0.0
info:
  title: H Plus Sports API
  version: 1.0.0
paths:
  /product/{productId}:
    get:
      parameters: 
        - in: path
          name: productId
          required: true
          schema:
            type: integer
            example: 12345
        - in: header
          name: customer-security-header
          required: false
          schema:
            type: integer
            example: 12312-323423-2323
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'
        500:
          $ref: '#/components/responses/500ApiError'
  /product:
    post:
      description: Add a product to the catalog
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Product'
      responses:
        200:
          description: The product has been created.
        500:
          $ref: '#/components/responses/500ApiError'
    get:
      parameters: 
        - $ref: '#/components/parameters/PageNumber'
        - $ref: '#/components/parameters/PageSize'
      responses:
        200:
          description: This is a list of the products in the catalog
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product'
        500:
          $ref: '#/components/responses/500ApiError'
components:
  parameters:
    PageNumber:
      in: query
      name: pageNumber
      description: Page number to return
      required: false
      schema:
        type: integer
        example: 1
    PageSize:
      in: query
      name: pageSize
      description: Number of results in the page
      required: false
      schema:
        type: integer
        example: 10
        maximum: 100    
  schemas:
    Product:
      type: object
      required: 
        - name
      properties:
        id:
          type: integer
          example: 400
        name:
          type: string
          example: Lemon Water
        description:
          type: string
          example: Lemon Water
        image_title:
          type: string
          example: mineral-water-lemon-lime
        image:
          type: string
          example: https://hplussport.com/images/1234
  responses:
    500ApiError:
      description: This is an unexpected error
      content:
        application/json:
          schema:
            type: object
            properties:
              statusCode:
                type: string
                example: 500
              message:
                type: string
                example: This is an error
            
 ```

Swagger UI

Once writing an API definition file like above: hsport-api.yaml, interactive documentation can be generated from this file using using Swagger UI.

Below figure shows how to generate the OpenAPI documentation.

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw11.jpg)

(1) Save a yaml file --> (2) Copy the yaml file to the /Swagger-UI/dist directory --> (3) Copy dist directory to /code_workspace --> (4) Change the name of dist to api_docs --> (5) Open CMD --> (6) Go to the /code_workspace directory --> (7) Issue http-server api-docs -a 127.0.0.1 -p 8081

When we enter the http://localhost:8081, then we can see the file that we made above.

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw12.jpg)

Building APIs within SwaggerHub

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/building-apis-within-swaggerhub?u=2169170

 In this chapter, we will shift our focus to SwaggerHub. SwaggerHub is a cloud-based development platform for API design and documentation with OpenAPI. 



In the Swagger Hub, when we click the '+' icon on the left side of the page, we can see the slide menu. With those menu, we can work some like: 

* Create new APIs
* Import and Document APIs
* Create New Domain
* Create New Organization
* Create New Project

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw13.jpg)


The Process of Creating New API

(1) Use template

(2) Save and See APIs int the pages

(3) Publish: Expose APIs from external clients

(4) Create new version

(5) Compare between two version



**Security schemes**

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/security-schemes?u=2169170

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw14.jpg)

(1) Click the '+' icon on the left side of the page

(2) Select 'OAuth2.0 Password'

(3) See the template file

(4) Copy the security part and paste to the existing API file

(5) Use security part within API resources

**Domain**

Domain is a namespace to use reusable components.

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/domains?u=2169170

(1) Click 'Create New Domain' on the left side of page

(2) Copy the schema part of the existing yaml files

(3) Paste them inside the domain file

(4) Change 'ref' element in the existing yaml files to use schema part in the domain

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw15.jpg)

This domain YAML file shows how to insert the existing schema into the domain yaml file, and especially it shows the way to use components inside another component in a domain.

```yaml
# OpenAPI version identifier - required for OpenAPI 3.0 domains
openapi: 3.0.0

#######################
# Optional info section
#######################
info:
  title: HPlus Sports
  description: Common components for HPlus Sport REST APIs
  version: "2.0.0"

components:

  ####################
  # Common data models
  ####################
  schemas:
    Order:
      type: object
      properties:
        id:
          type: integer
          example: 1
        productId:
          type: integer
          example: 1234
        quantity:
          type: integer
          example: 1
        orderDate:
          type: string
          format: date-time
          example: 2019-01-10T16:37:30-08:00
        customer:
          # this shows the way to use Customer component inside another component
          $ref: '#/components/schemas/Customer'
    Customer:
      type: object
      required:
        - firstName
        - lastName
        - customerNumber
      properties:
        customerNumber:
          type: string
          example: d290f1ee
        firstName:
          type: string
          example: John
        lastName:
          type: string
          example: Smith
        phone:
          type: string
          example: '555-555-5555'
```

This snippet shows how to use domain inside the existing yaml files

``` yaml
paths:
  /order:
    post:
     security: 
       - password: [write]
     requestBody:
       content:
         application/json:
           schema:
             # this shows how to use domain
             $ref: 'https://api.swaggerhub.com/domains/hplussport1/hplus/2.0.0#/components/schemas/Order'
     responses:
       200:
         description: This is a successful response
         content:
           application/json:
             schema:
               # this shows how to use domain
               $ref: 'https://api.swaggerhub.com/domains/hplussport1/hplus/2.0.0#/components/schemas/Order'
```

Enforcing API standards

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/enforcing-api-standards?u=2169170

Swagger provides a way to adopt the best practices for an organization's API definitions by establishing standards at the organization level. 

(1) Click the organization name on the left side of the page

(2) Click "gear" icon in upper right of the page

(3) Click "Standardizations" tab

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw16.jpg)

Auto Mocking APIs

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/auto-mocking-apis?u=2169170

Swagger supports the ability to mock APIs, which imitates a real APIs by providing realistic responses to requests.

In normal case for mock APIs,

(1) Click API name on Swagger Hub

(2) Click "view" icon

(3) Click "Try it out" 

(4) Click "Execute"

(5) See the result

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw17.jpg)

However, in the imported APIs cases, it doesn't provide the mock APIs features. So, for this case, we need to do with different way:

(1) Click on the API name on Swagger Hub

(2) Click the name inside on the left side of the page

(3) Click on "Integrations" tab button

(4) Click on "Add New Integration" button

(5) Put the integration name

(5) Click "Create" button and "Done" button

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw18.jpg)
 
Now, we will use this integration component to the imported API

(6) Click the "Gear" icon on the left side of the page

(7) Copy the url

(8) Open the imported API yaml

(9) Write the server part

(10) Replace the "/<owner>/<api>/<version>" in the url to the real information, which is in the URL on the browser

(11) Click "Save" button

(12) Click "view" icon

(13) See the "Try it out" button on the simulation page

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw19.jpg)

**Project architecture**

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/project-architecture?u=2169170

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw21.jpg)

**Generating server stubs and client SDKs**

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/building-an-api-client?u=2169170

We'll use the API definition file to generate several components in the system. We'll build out a virtual server that can mock API calls in Swagger Hub, and an angular client SDK for calling that API.
In the end, we will replace Swagger Hub to API Gateway such as Apigee for production operation.

With this Swagger API, we can generate the API design to source codes for diverse programming languages of frentend and backend.

First, this picture shows how the swagger API can be generated to backend source code.

(1) Click to the "Export" button

(2) Click "Server Stub"

(3) Click "Spring" 

(4) Input project name, in this time, we input hsports-catalog-server

(5) Click "Save" button

When you go to the inside the project directory, we can see Spring Java source code. 

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw22.jpg)

Also, we can generate client side source code, which is a API cunsumer.

As you can see the below picture,

(1) Click to the "Export" button

(2) Click "Client SDK"

(3) Click "typescript-angular"

(4) Input project name, int this time, we will input "hsports-catalog-client"

(5) Click "Save" button

So, now we can obtain both server-side and client-side source codes.

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw23.jpg)

**Building an API client**

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/building-an-api-client?u=2169170

The next step is that we need to copy all generated client source code to the angluar app named "hsports-client-app"

And, open the visualstudiocode and when you open the hsports-client-app, you can find  inside the source code 

Install angular using "npm install" command in visualstudiocode cli.

Run angluar app using "ng serve" command.

Now you can see the frontend page, which is created with angular framework.

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw24.jpg)

**Client SDK internals**

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/client-sdk-internals?u=2169170

When we look at source code structure inside the angular app, we can see the "product.service.ts", which inlcudes API pointing to server side application.

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw25.jpg)

**API implementation**

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/api-implementation?u=2169170

We already generated server side Java source code from Swagger hub. In this session, we will see how to utilize the source code in the real world project.

The steps for this are:

(1) "Import source codes generated in Swagger into Eclipse".

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw26.jpg)

(2) Prepare the data service Spring java file

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw27.jpg)

(3) Import Product date service in Controller and get all product data / each product information

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw28.jpg)

(4) Run Spring boot application

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw29.jpg)

(5) Get all product data from Application

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw30.jpg)

(6) Get product data from Application

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw31.jpg)

**Packaging the API implementation**

To create java Spring packaging, we can use maven. Set "clean package" in the goals field.

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw32.jpg)

Then, we can see the packaging jar file in workspace project target directory.

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw33.jpg)














**Hosting APIs in Azure <-- **
**API server setup <-- IBM Cloud and Kubernetes**

**Publishing public APIs**

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/publishing-public-apis?u=2169170

After hosting our application on the real server, we will publish our APIs externally by clicking "publish" and "Share & Collaborate" button.

(1) Hosting application (See the Microservice and Kubernetes Guide)

(2) Add the hosting domain address to the server part in the API yaml file

(3) Click "Publish" Button

(4) Select "public" and "PUBLISH VERSION" on the window 

(5) Click "Share & Collaborate" button

![ms1](https://github.com/JongkukJayLee/Microservice/blob/master/images/sw20.jpg)

**API management with Apigee**

It shows google API-Gateway, apigee.

https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/api-management-with-apigee?u=2169170

Monitoring API usage
https://www.linkedin.com/learning/building-apis-with-swagger-and-the-openapi-specification/monitoring-api-usage?u=2169170





