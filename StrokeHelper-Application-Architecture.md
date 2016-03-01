In this application, rather than creating an Activity for each of the four main screens and 8 sub screens, we used a FragmentActivity with four main Fragments and 8 sub Fragments. In the architecture, MainActivity extends FragmentActivity and has a ListFragment on the left side worked as level one menu navigation, which including:

 Figure 1 show the architecture of StrokeHelper Application.

![](https://cloud.githubusercontent.com/assets/3183689/13439006/3e155da2-dff4-11e5-93a6-496d52b861cd.jpg)

                    Figure 1 Architecture of StrokeHelper