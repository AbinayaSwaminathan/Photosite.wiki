Follow the below steps to push the image to the docker hub. Give these commands in ruby mine ide-PhotoSite project's terminal:
Creating, running, and pushing image:

docker build -t abinaya1604/photosite:photositeapp .

docker run abinaya1604/photosite:photositeapp

docker push abinaya1604/photosite:photositeapp

![page1](https://user-images.githubusercontent.com/79540472/109596913-03c39b00-7acc-11eb-9bc9-0e6f213146d8.png)

![page2](https://user-images.githubusercontent.com/79540472/109596950-16d66b00-7acc-11eb-921d-4009955f994f.png)

![page3](https://user-images.githubusercontent.com/79540472/109596972-235ac380-7acc-11eb-871c-9738116651b5.png)

Once it gets pushed into dockerhub->tags then Build and run the image using these commands

docker-compose build

docker-compose run web rails db:create db:migrate

docker-compose up

![page4](https://user-images.githubusercontent.com/79540472/109597151-851b2d80-7acc-11eb-88f3-3f5b0d922081.png)

![page5](https://user-images.githubusercontent.com/79540472/109597196-9b28ee00-7acc-11eb-953b-ba9cd854b6c1.png)

We can run and open PhotoSite app from docker desktop as well.
![page6](https://user-images.githubusercontent.com/79540472/109598245-c19b5900-7acd-11eb-8361-da46e85ebca2.png)

Open dockerhub in web browser and see PhotoSite repository-> tags tab. Now, you must be able to see photositeapp
 image : https://hub.docker.com/repository/docker/abinaya1604/photosite
![page7](https://user-images.githubusercontent.com/79540472/109597999-35893180-7acd-11eb-84f6-965c4e41088a.png)


