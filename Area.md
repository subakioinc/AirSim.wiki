# SurveyArea
```python

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

class GasWaypoint:
    def __init__(self, p):
        self.x = p.x
        self.y = p.y
        self.visited = False
        self.measured = -1
        self.guess = -1

class SurveyArea:
    def __init__(self,p1, p2, size):
        self.p1 = p1
        self.p2 = p2
        self.size = size
        self.StartX = 0.0
        self.StartY = 0.0
        self.EndX = 0.0
        self.EndY = 0.0
        self.waypoints = []
    
    def createArray(self):
        if p1.x > p2.x:
            self.StartX = p2.x 
            self.EndX = p1.x 
        else:
            self.StartX = p1.x 
            self.EndX = p2.x        
        if p1.y > p2.y :
            self.StartY = p2.y 
            self.EndY = p1.y 
        else:
            self.StartY = p1.y 
            self.EndY = p2.y
        centerX_dis = self.size/2
        centerY_dis = self.size/2
        print("StartX: ", self.StartX, "StartY: ", self.StartY)
        print("EndX: ", self.EndX, "EndY: ", self.EndY)
        curX = self.StartX
        curY = self.StartY
        print("curX : ", curX, "curY: ", curY)
        while (curX + centerX_dis) < self.EndX :
            temp_row = []
            curY = self.StartY
            #self.StartY = self.StartY + self.size
            while curY + centerY_dis < self.EndY :
                waypoint = Point(curX + centerX_dis, curY + centerY_dis)
                temp_row.append(waypoint)
                curY = curY + self.size
            self.waypoints.append(temp_row)
            curX = curX + self.size
        

s = SurveyArea(p2, p1, 3)
s.createArray()

for x in s.waypoints:
    for y in x:
        print("x: ", y.x, "y: ", y.y)

```