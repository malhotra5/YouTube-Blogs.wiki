This is the code requested for my linear regression video.

```python
# Run: python3 -m manim pythonFile.py ClassName -pl
# Example: python3 -m manim example_scenes.py SquareToCircle -pl

from big_ol_pile_of_manim_imports import *
import cv2
import sklearn
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.metrics import mean_squared_error
import pandas as pd
import matplotlib.pyplot as plt
from sklearn import datasets


class SimpleLinearReg(GraphScene):
    CONFIG = {
        "x_min": -1,
        "x_max": 20,
        "y_min": -1,
        "y_max": 14,
        "graph_origin": 2.5 * DOWN + 4 * LEFT,
        "function_color": WHITE,
        "axes_color": BLUE
    }

    def construct(self):
        #Intro to video
        title = TextMobject("Linear Regression")
        subTitle = TextMobject("An Overview")

        title.shift(0.5 * UP)
        subTitle.next_to(title, DOWN)

        self.play(Write(title))
        self.play(Write(subTitle))

        self.play(ApplyMethod(title.shift, 3*UP), FadeOut(subTitle))


        self.setup_axes(animate=True)
        func_graph=self.get_graph(self.func_to_graph,self.function_color)

        cords = []
        for i in range(2,19):
            finalPoint = self.coords_to_point(i, self.func_to_graph(i))
            cords.append(Dot(finalPoint))
            linearFuncCords = VGroup(cords)

        eq = ["$Y$", "$=$", "$mX$", "$+$", "$b$"]
        eq2 = TextMobject(*eq)
        mergeEq = VGroup(*eq2)
        mergeEq.shift(2*UP)


        self.play(FadeIn(linearFuncCords))
        self.play(ShowCreation(func_graph))
        self.play(Write(mergeEq))

        self.wait(2)
    def func_to_graph(self, x):
        return (1 / 2 * x + 1)

class MessyData(GraphScene):
    CONFIG = {
        "x_min": -1,
        "x_max": 27,
        "y_min": -1,
        "y_max": 15,
        "y_axis_height": 6,
        "x_axis_height": 20,
        "graph_origin": 2.5 * DOWN + 4 * LEFT,
        "function_color": TEAL_E,
        "axes_color": BLUE,
    }

    def construct(self):
        #Data from diabetes dataset provided by sklearn
        diabetes = datasets.load_diabetes()
        diabetes_X = diabetes.data[:, np.newaxis, 2]

        diabetes_X_train = diabetes_X[:-20] *100+10
        diabetes_X_test = diabetes_X[-20:]

        diabetes_y_train = diabetes.target[:-20] /24
        diabetes_y_test = diabetes.target[-20:]

        regr = LinearRegression()
        regr.fit(diabetes_X_train, diabetes_y_train)
        print('Coefficients: \n', regr.coef_)

        #print(diabetes.DESCR    )


        self.setup_axes()

        dataX = [0,1,2,3,4,5,6,7,8,9]

        dataY = [1,3,2,5,7,8,8,9,10,12]

        cords = []
        print(max(diabetes_X_train))
        print(max(diabetes_y_train))
        for i in range(len(diabetes_X_train)):
            cords.append(Dot(self.coords_to_point(diabetes_X_train[i], diabetes_y_train[i]), **{"radius": 0.05}))

        cordinates = VGroup(cords)

        func_graph=self.get_graph(self.func_to_graph,self.function_color)

        cordChoice = 11
        vert_line = self.get_vertical_line_to_graph(cordChoice,func_graph,color=PINK)

        x = self.coords_to_point(cordChoice, self.func_to_graph(cordChoice))
        y = self.coords_to_point(0, self.func_to_graph(cordChoice))
        horz_line = Line(x,y, color=PINK)


        self.play(FadeIn(cordinates))
        self.play(ShowCreation(func_graph))
        print("over ")

    def func_to_graph(self,x):
        #Slope found from linear regression
        return 0.69093244*x


class NotationIntro(Scene):
    def construct(self):
        notation = TextMobject("Notations and Terms", color=BLUE)
        reason1 = TextMobject("$ \\bullet  \ Common \ terms$")
        reason2 = TextMobject("$  \\bullet \ Resources \ and \ tutorials $")
        reason3 = TextMobject("$ \\bullet \ Understand \ other \ people $")

        notation.scale(2)

        reason2.shift(DOWN)
        reason3.shift(2*DOWN)

        reason1.to_edge()
        reason2.to_edge()
        reason3.to_edge()

        reason1.shift(2*RIGHT)
        reason2.shift(2*RIGHT)
        reason3.shift(2*RIGHT)


        self.play(Write(notation))
        self.play(ApplyMethod(notation.shift, 2*UP))
        self.play(Write(reason1))
        self.add(reason1.fade_to("#acacac", 1))
        self.play(Write(reason2))
        self.add(reason2.fade_to("#acacac", 1))
        self.play(Write(reason3))




class Notations(Scene):
    def construct(self):
        hypothesis = TextMobject("Hypothesis", color=BLUE)
        eq = ["$h_{\\theta}(X)$", "$= \\theta_{0} + \\theta_{1}X$"]
        eq2 = TextMobject(*eq)

        for i,item in enumerate(eq2):
            if(i != 0):
                item.next_to(eq2[i-1],RIGHT)

        hypothesis_eq = VGroup(*eq2)

        model = TextMobject("Model", color=BLUE)
        model_hyp = TextMobject("$h_{\\theta}(X)$")
        model_eq_example1 = TextMobject("$h_{\\theta}(X) = 1 + 2X$")
        model_eq_example2 = TextMobject("$h_{\\theta}(X) = 3 + 0.4X$")
        model_eq_example3 = TextMobject("$h_{\\theta}(X) = 2 + 5X$")

        hypothesis.shift(1.5*UP)
        hypothesis.scale(2)
        hypothesis_eq.scale(1.3)

        model.shift(1.5*UP)
        model.scale(2)
        model_hyp.scale(1.3)

        model_eq_example1.move_to(np.array([-4, -1.5, 0]))
        model_eq_example2.move_to(np.array([0, -1.5, 0]))
        model_eq_example3.move_to(np.array([4, -1.5 ,0]))

        model_eq_example1.scale(0.7)
        model_eq_example2.scale(0.7)
        model_eq_example3.scale(0.7)



        self.play(Write(hypothesis))
        self.play(Write(hypothesis_eq))

        self.play(ReplacementTransform(hypothesis, model), ApplyMethod(hypothesis_eq[0].center), FadeOutAndShiftDown(hypothesis_eq[1]))

        self.play(ApplyMethod(hypothesis_eq[0].shift, 1*UP), ApplyMethod(model.shift, 1*UP))
        self.play(ShowCreation(Line(np.array([0, 0.5, 0]), np.array([0, -0.5, 0]), color=GREEN)), ShowCreation(Line(np.array([0,-0.5,0]), np.array([-4,-0.5,0]), color=GREEN)), ShowCreation(Line(np.array([0,-0.5,0]), np.array([4,-0.5,0]), color=GREEN)))
        self.play(ShowCreation(Line(np.array([-4,-0.5,0]), np.array([-4,-1,0]), color=GREEN)), ShowCreation(Line(np.array([4,-0.5,0]), np.array([4,-1,0]), color=GREEN)), ShowCreation(Line(np.array([0,-0.5,0]), np.array([0,-1,0]), color=GREEN)))

        self.play(Write(model_eq_example1), Write(model_eq_example2),Write(model_eq_example3))
        self.wait(2)


class Filler(Scene):
    def construct(self):
        fill = TextMobject("Hmm, I get it. But ...", color=BLUE)
        fill.scale(2)

        self.play(Write(fill))

class Why(Scene):
    def construct(self):
        text = TextMobject("Why even use it?", color=ORANGE)
        text.scale(2)

        self.play(Write(text))

class ExampleScenario(GraphScene):
    CONFIG = {
        "x_min": -1,
        "x_max": 27,
        "y_min": -1,
        "y_max": 15,
        "y_axis_height": 6,
        "x_axis_height": 20,
        "graph_origin": 2.5 * DOWN + 4 * LEFT,
        "function_color": TEAL_E,
        "axes_color": BLUE,
        "y_axis_label": "$ \\small Price \ of \ house \ (\\$)$",
        "x_axis_label": "$ \\small Size \ of \ house \ (ft)^2$"
    }


    def construct(self):
        diabetes = datasets.load_diabetes()
        diabetes_X = diabetes.data[:, np.newaxis, 2]


        diabetes_X_train = diabetes_X[:-20] *100+10
        diabetes_X_test = diabetes_X[-20:]

        diabetes_y_train = diabetes.target[:-20] /24
        diabetes_y_test = diabetes.target[-20:]

        regr = LinearRegression()
        regr.fit(diabetes_X_train, diabetes_y_train)
        print('Coefficients: \n', regr.coef_)

        #print(diabetes.DESCR    )


        self.setup_axes()

        dataX = [0,1,2,3,4,5,6,7,8,9]

        dataY = [1,3,2,5,7,8,8,9,10,12]

        cords = []
        print(max(diabetes_X_train))
        print(max(diabetes_y_train))
        for i in range(len(diabetes_X_train)):
            cords.append(Dot(self.coords_to_point(diabetes_X_train[i], diabetes_y_train[i]), **{"radius": 0.05}))

        cordinates = VGroup(cords)

        func_graph=self.get_graph(self.func_to_graph,self.function_color)

        cordChoice = 11
        vert_line = self.get_vertical_line_to_graph(cordChoice,func_graph,color=PINK)

        x = self.coords_to_point(cordChoice, self.func_to_graph(cordChoice))
        y = self.coords_to_point(0, self.func_to_graph(cordChoice))
        horz_line = Line(x,y, color=PINK)


        self.play(FadeIn(cordinates))
        self.play(ShowCreation(func_graph))

        self.play(ShowCreation(vert_line))
        self.play(ShowCreation(horz_line))

        desc = TextMobject("Predicted Price", color=ORANGE)
        desc.scale(0.6)

        desc.shift(5.2*LEFT+0.4*UP)
        self.play(Write(desc))

        print("over ")

    def func_to_graph(self,x):
        return 0.69093244*x

class NextSteps(Scene):
    def construct(self):
        next = TextMobject("Next Steps")
        costFunction = TextMobject("Cost Function", color=BLUE)
        gradDescent = TextMobject("Gradient Descent", color=BLUE)
        costFunc = TextMobject("$J(\\theta_{0}, \\theta_{1}) = \\frac{1}{2m} \\sum\\limits_{i=1}^{m}(h_{\\theta}(x^{(i)}) - y^{(i)})^2$")
        gradDes1 = TextMobject("$\\theta_{0} = \\theta_{0} - \\alpha \\frac{1}{m} \\sum\\limits_{i=1}^{m} (h_{\\theta}(x^{(i)}) - y^{(i)})$")
        gradDes2 = TextMobject("$\\theta_{1} = \\theta_{1} - \\alpha \\frac{1}{m} \\sum\\limits_{i=1}^{m} (h_{\\theta}(x^{(i)}) - y^{(i)}) \\cdot x^{(i)}$")
        image = cv2.imread("myProjects/YouTube/linearRegression/darkGradDes.png")
        img = ImageMobject(image)

        next.shift(3*UP)
        next.scale(2)

        costFunction.shift(2*UP+3*LEFT)
        gradDescent.shift(2*UP+3*RIGHT)

        costFunc.shift(1*UP + 3*LEFT)
        costFunc.scale(0.6)

        gradDes1.shift(UP+3*RIGHT)
        gradDes2.shift(0.2*DOWN+3*RIGHT)
        gradDes1.scale(0.6)
        gradDes2.scale(0.6)

        img.shift(2*DOWN + LEFT)
        img.scale(1.4)


        self.play(Write(next))
        self.play(Write(costFunction))
        self.play(Write(costFunc))

        self.play(Write(gradDescent))
        self.play(Write(gradDes1), Write(gradDes2))

        self.play(ShowCreation(img))
        self.wait(2)

```
