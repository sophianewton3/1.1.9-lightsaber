import turtle
import random

#  the screen
screen = turtle.Screen()
screen.bgcolor("black")
screen.title("Purple Lightsaber")
screen.tracer(2)  # speed up the drawing by reducing screen updates
# turtle
pen = turtle.Turtle()
pen.hideturtle()

# wierd prep to draw the lightsaber  

def draw_blade_line(line_color, line_size, step_length, step_count):
    pen.pencolor(line_color)
    pen.pensize(line_size)
    for step in range(step_count):
        pen.forward(step_length)

# STARS

number_of_stars = 500
star_min_x = -500
star_max_x = 500
star_min_y = -500
star_max_y = 500

for star_index in range(number_of_stars):
    star_x = random.randint(star_min_x, star_max_x)
    star_y = random.randint(star_min_y, star_max_y)

    pen.penup()
    pen.goto(star_x, star_y)
    pen.pendown()

    pen.pencolor("white")
    pen.pensize(2)
    pen.dot(3)

screen.tracer(1)  # revert speed up to normal for the rest of the drawing

# HILT
# starting position for the hilt
hilt_start_x = -150
hilt_start_y = -180

pen.penup()
pen.goto(hilt_start_x, hilt_start_y)
pen.setheading(90)  # 90 degrees = straight up
pen.pendown()

# main hilt body
hilt_length = 120
hilt_thickness = 18
pen.pencolor("#C0C0C0")
pen.pensize(hilt_thickness)
pen.forward(hilt_length)

# grip
pen.penup()
pen.goto(hilt_start_x, hilt_start_y)
pen.setheading(90)
pen.pendown()

grip_length = 60
grip_thickness = 16
pen.pencolor("#404040")
pen.pensize(grip_thickness)
pen.forward(grip_length)

# rings
ring_length = 10
ring_thickness = 18

pen.penup()
pen.goto(hilt_start_x, hilt_start_y + 80)
pen.setheading(90)
pen.pendown()
pen.pencolor("#A9A9A9")
pen.pensize(ring_thickness)
pen.forward(ring_length)

pen.penup()
pen.goto(hilt_start_x, hilt_start_y + 100)
pen.setheading(90)
pen.pendown()
pen.forward(ring_length)

# BLADE  GLOWY BLADE :DDDDDD

blade_start_x = hilt_start_x
blade_start_y = hilt_start_y + hilt_length

# how long the blade is ;>
blade_step_length = 9       # how far forward each move
blade_step_count = 40       # how many moves (controls blade length)

# each layer has: [color, thickness]
# outer layers are lighter and thicker
# inner layer is darkest and thinnest
blade_layers = [
    ["#F6DDEF", 30], 
    ["#FFC4F5", 24], 
    ["#F894E0", 20], 
    ["#EB64C9", 14]     
]
#wierd wierdos to make layer sizes bc making things glow is
for layer_index in range(len(blade_layers)):
    layer_color = blade_layers[layer_index][0]
    layer_size = blade_layers[layer_index][1]

    pen.penup()
    pen.goto(blade_start_x, blade_start_y)
    pen.setheading(90)
    pen.pendown()

    draw_blade_line(layer_color, layer_size,
                    blade_step_length, blade_step_count)

#cool quote
pen.penup()
pen.goto(-100, 200)
pen.pencolor("#FFE81F")
pen.write("Rebellions are built on hope.", font=("Arial Black", 25, "bold"))
turtle.done()
