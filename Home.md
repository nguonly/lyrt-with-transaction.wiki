## Welcome to the lyrt-with-transaction wiki!

Some texts are extracted from the paper titles **Consistent Unanticipated Adaptation for Context-Dependent Applications** to appear in the COP'16.

This section focuses on runtime architecture that allows unanticipated adaptation by means of roles reloading. 

## Runtime Architecture
![Runtime Architecture](https://github.com/nguonly/lyrt-with-transaction/blob/master/runtime-architecture.png)

The architecture consists of 4 main components namely Preparation, Watcher Service, Unanticipated Adaptation and Dynamic Instance Binding Runtime. In these four components, there are 7 steps in total to be completed for adapting new behaviors. First, unknowingly new behaviors are required for application update. Second those behaviors are coded as roles and compiled (Prepa- ration). New roles are going to be bound to existing core objects; so that the core instances must be queried for identity from the runtime (Step 3) by a given tool. After that, the required unanticipated operations are configured in the Adaptation.xml in Step 4, whose structure is explained later. Next is a function of the Watcher Service, a daemon executing in a separate thread, that monitors the change of XML file and fires events to an Unanticipated Adaptation component. In step 5, the Unanticipated Adaptation component handles the parsing of XML files conforming to the adaptation operations that align with the API in the Runtime. In step 6, the runtime performs tasks with respect to instructions defined in XML file. Finally, in step 7, classes are reloaded and bound to particular running objects granting new behaviors.

### A Case Study of Snake Game
To demonstrate our effectiveness of role runtime unanticipated adaptation, we pick up the arcade board snake game that can be adapted during runtime by introducing new roles as a case study. The full implementation of snake game is located in the test and snake package.

![Snake Game Diagram](https://github.com/nguonly/lyrt-with-transaction/blob/master/full-snake-diagram.png)

In this example, there are three roles associated with the snake game namely `Obstacle`, `MovingFood` and `PassingWall`. The UI is shown below. Let the game runs and starts unanticipated adaptation in the sense that developers want to introduce the new logics or bug fixes to the game. We present three unanticipated adaptation scenarios:

1. adding obstacles to board
2. enabling food to randomly move
3. allowing snake to pass through wall

![Snake Game UI](https://github.com/nguonly/lyrt-with-transaction/blob/master/snake-ui-adaptation.png)

#### Scenario 1: adding/removing obstacles
The purpose of this scenario is to add the new feature by explicit method call and demonstrates the ability of `ClassReloader`. Obstacles are just cells with type set to be the obstacle in the `Board` instance. Thus to be able to add or remove obstacles during runtime, `Obstacle` role is introduced to be played by `Board` instance. With reference to our role runtime unanticipated adaptation architecture, first `Obstacle` role is defined and compiled. It sample code is shown below.

``` java
public class Obstacle{
  public void defineObstacle(){
    RegisryManager reg = RegistryManager.getInstance();
    Board board = (Board)reg.getRootPlayer(null, this);
    for(int col=10; col<20; col++){
      board.setCellType(15, col, Cell.TYPE_OBSTACLE);
    }
  }
}
```

The adaptation xml that causes unanticipated adaptation should look like as follows:

``` xml
<?xml version="1.0"?>
<adaptation>
  <compartment type="Compartment" id="1921595561">
    <rebind coreId="793589513" roleType="net.runtime.role.snake.Obstacle">
      <invoke method="defineObstacle" returnType="void"></invoke>
    </rebind>
  </compartment>
</adaptation>
```

#### Scenario 2: Enabling Moving Food
This scenario presents that new functionality is easily integrated by only just binding role without any explicit method invocation as the previous scenario. Moreover, to retain the original functionality, developers just configure `unbind` operation.

``` java
public class MovingFood implements ActionListener {
    final static int DELAY = 500;

    Timer foodTimer;

    public MovingFood(){
        foodTimer = new Timer(DELAY, this);
        foodTimer.start();
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        startMovingFood();
    }

    public void startMovingFood(){
        //get the player
        BoardPanel boardPanel = (BoardPanel) RegistryManager.getInstance().getRootPlayer(null, this);
        if(boardPanel == null) return;//prevent from Runtime exception when unbound occurs
        Board board = boardPanel.getBoard();

        while(true){
            //get next cell
            Cell foodCell = board.getFoodCell();
            Cell nextCell = getRandomCell(board, foodCell);
            if(nextCell.getType() == Cell.CELL_TYPE_EMPTY){
                //Reset old food cell
                board.setCellType(foodCell.getRow(), foodCell.getCol(), Cell.CELL_TYPE_EMPTY);

                //Set new food cell
                board.setFoodCell(nextCell.getRow(), nextCell.getCol());
                break;
            }
        }
        //Position the food on board panel
        boardPanel.positionFood();
    }

    private Cell getRandomCell(Board board, Cell currentPosition) {
        //next direction
        int direction = (int)(Math.random()*4);

        int row = currentPosition.getRow();
        int col = currentPosition.getCol();

        if (direction == Router.DIRECTION_RIGHT) {
            col++;
        } else if (direction == Router.DIRECTION_LEFT) {
            col--;
        } else if (direction == Router.DIRECTION_UP) {
            row--;
        } else if (direction == Router.DIRECTION_DOWN) {
            row++;
        }

        Cell[][] cells = board.getCells();
        return cells[row][col];
    }
}
```

The adaptation xml looks like this.

``` xml
<?xml version="1.0"?>
<adaptation>
    <compartment type="net.runtime.role.actor.Compartment" id="1921595561" >
        <rebind coreId="20132171" roleType="net.runtime.role.snake.MovingFood" />
        <!--<unbind coreId="20132171" roleType="net.runtime.role.snake.MovingFood" />-->
    </compartment>
</adaptation>
```

#### Scenario 3: Passing Through Walls
The aim of this scenario is to show the role method dispatch. The idea is that whenever core object and role has the same method signature, the invocation priority is given to role. In this case, the `Router` object has `getNextCell()` method to get the next movement cell based on its current direction. Then we modify the checking crash logic to allow passing through the wall but still to crash when the snake hits the obstacles.

``` java
public class PassingWall {
    public Cell getNextCell(Cell currentPosition) {
        Router router = (Router) RegistryManager.getInstance().getRootPlayer(null, this);
        Board board = router.getBoard();

        int row = currentPosition.getRow();
        int col = currentPosition.getCol();

        if (router.getDirection() == Router.DIRECTION_RIGHT) {
            col++;
            if(col==board.getColCount()-1) col=1;
        } else if (router.getDirection() == Router.DIRECTION_LEFT) {
            col--;
            if(col == 0) col = board.getColCount() - 2;
        } else if (router.getDirection() == Router.DIRECTION_UP) {
            row--;
            if(row == 0) row = board.getRowCount() - 2;
        } else if (router.getDirection() == Router.DIRECTION_DOWN) {
            row++;
            if(row == board.getRowCount()-1) row = 1;
        }

        return  router.getBoard().getCells()[row][col];
    }
}
```

The adaptation xml is given below.

``` xml
<?xml version="1.0"?>
<adaptation>
    <compartment type="net.runtime.role.actor.Compartment" id="1921595561" >
        <rebind coreId="1878246837" roleType="net.runtime.role.snake.PassingWall" />
        <!--<unbind coreId="1878246837" roleType="net.runtime.role.snake.PassingWall" />-->
    </compartment>
</adaptation>
```