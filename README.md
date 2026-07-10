#include <GLUT/glut.h>
#include <cmath>

float carX = -200;
float cloudX = 0;

void drawRect(float x, float y, float w, float h) {
    glBegin(GL_QUADS);
    glVertex2f(x,y); glVertex2f(x+w,y);
    glVertex2f(x+w,y+h); glVertex2f(x,y+h);
    glEnd();
}

void drawCircle(float cx, float cy, float r) {
    glBegin(GL_TRIANGLE_FAN);
    glVertex2f(cx, cy);
    for(int i=0; i<=100; i++) {
        float a = 2 * 3.1416 * i / 100;
        glVertex2f(cx + cos(a)*r, cy + sin(a)*r);
    }
    glEnd();
}

void building(float x, float y, float w, float h) {
    glColor3f(0.08, 0.09, 0.16);
    drawRect(x, y, w, h);

    glColor3f(1.0, 0.8, 0.25);
    for(float i=x+10; i<x+w-10; i+=25) {
        for(float j=y+20; j<y+h-20; j+=35) {
            drawRect(i, j, 10, 15);
        }
    }
}

void display() {
    glClear(GL_COLOR_BUFFER_BIT);

    // sky
    glColor3f(0.02, 0.03, 0.12);
    drawRect(0, 0, 900, 600);

    // moon
    glColor3f(1.0, 0.95, 0.65);
    drawCircle(760, 500, 45);

    // stars
    glColor3f(1,1,1);
    drawCircle(80,520,2); drawCircle(160,470,2);
    drawCircle(300,540,2); drawCircle(460,500,2);
    drawCircle(610,550,2); drawCircle(700,430,2);

    // clouds
    glColor3f(0.18, 0.20, 0.30);
    drawCircle(120 + cloudX, 500, 25);
    drawCircle(150 + cloudX, 515, 30);
    drawCircle(185 + cloudX, 500, 25);

    drawCircle(420 + cloudX, 455, 20);
    drawCircle(450 + cloudX, 470, 28);
    drawCircle(485 + cloudX, 455, 22);

    // buildings
    building(30, 170, 90, 220);
    building(140, 170, 110, 300);
    building(275, 170, 85, 250);
    building(385, 170, 130, 340);
    building(540, 170, 100, 270);
    building(665, 170, 95, 310);
    building(785, 170, 85, 230);

    // road
    glColor3f(0.05, 0.05, 0.06);
    drawRect(0, 0, 900, 170);

    glColor3f(1.0, 0.85, 0.2);
    for(int i=0; i<900; i+=90) {
        drawRect(i+20, 80, 45, 6);
    }

    // street lights
    for(int i=70; i<900; i+=180) {
        glColor3f(0.15,0.15,0.15);
        drawRect(i, 165, 8, 90);
        glColor3f(1.0,0.9,0.4);
        drawCircle(i+4, 260, 16);
    }

    // car
    glColor3f(0.9, 0.05, 0.08);
    drawRect(carX, 45, 130, 35);
    drawRect(carX+25, 80, 70, 35);

    glColor3f(0.6, 0.9, 1.0);
    drawRect(carX+35, 88, 22, 20);
    drawRect(carX+63, 88, 22, 20);

    glColor3f(0,0,0);
    drawCircle(carX+30, 42, 15);
    drawCircle(carX+100, 42, 15);

    glColor3f(0.85,0.85,0.85);
    drawCircle(carX+30, 42, 7);
    drawCircle(carX+100, 42, 7);

    glutSwapBuffers();
}

void update(int value) {
    carX += 4;
    if(carX > 950) carX = -180;

    cloudX += 0.3;
    if(cloudX > 500) cloudX = -500;

    glutPostRedisplay();
    glutTimerFunc(16, update, 0);
}

void setup() {
    glClearColor(0,0,0,1);
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    gluOrtho2D(0, 900, 0, 600);
}

int main(int argc, char** argv) {
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(900, 600);
    glutCreateWindow("Animated Night City Scene - C++ GLUT");

    setup();

    glutDisplayFunc(display);
    glutTimerFunc(16, update, 0);

    glutMainLoop();
    return 0;
}