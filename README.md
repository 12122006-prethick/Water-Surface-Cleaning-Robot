import java.util.Random;
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

// --- Sensor Module ---
class SensorModule {
    Random random = new Random();

    public boolean detectWaste() {
        return random.nextInt(10) < 5; // 50% chance
    }

    public boolean detectObstacle() {
        return random.nextInt(10) < 2; // 20% chance
    }
}

// --- Navigation Module ---
class NavigationModule {
    private int x = 0;
    private int y = 0;
    private int direction = 0; // 0: right, 1: down, 2: left, 3: up

    public void moveForward() {
        System.out.println("Navigation: Moving forward...");
        switch (direction) {
            case 0: x = Math.min(x + 1, 19); break; // right
            case 1: y = Math.min(y + 1, 19); break; // down
            case 2: x = Math.max(x - 1, 0); break; // left
            case 3: y = Math.max(y - 1, 0); break; // up
        }
    }

    public void turnLeft() {
        System.out.println("Navigation: Turning left...");
        direction = (direction + 3) % 4;
    }

    public void turnRight() {
        System.out.println("Navigation: Turning right...");
        direction = (direction + 1) % 4;
    }

    public void stop() {
        System.out.println("Navigation: Robot stopped.");
    }

    public void setDirection(int dir) {
        this.direction = dir;
    }

    public int getX() { return x; }
    public int getY() { return y; }
    public int getDirection() { return direction; }
}

// --- Waste Collection Module ---
class WasteCollectionModule {
    private int wasteCollected = 0;

    public void collectWaste() {
        wasteCollected++;
        System.out.println("Waste Collection: Waste collected! Total waste: " + wasteCollected);
    }

    public int getTotalWaste() {
        return wasteCollected;
    }
}

// --- Power Management Module ---
class PowerManagementModule {
    private int batteryLevel = 100;

    public void consumePower(int amount) {
        batteryLevel -= amount;
        if (batteryLevel < 0) batteryLevel = 0;
    }

    public boolean isLowBattery() {
        return batteryLevel <= 20;
    }

    public void recharge() {
        System.out.println("Power: Recharging...");
        batteryLevel = 100;
        System.out.println("Power: Battery fully charged!");
    }

    public int getBatteryLevel() {
        return batteryLevel;
    }
}

// --- Control Module ---
class ControlModule {
    private SensorModule sensors;
    private NavigationModule navigation;
    private WasteCollectionModule collector;
    private PowerManagementModule power;
    private Dashboard dashboard;
    private boolean running = false;
    private boolean paused = false;
    private Thread operationThread;
    private java.util.List<int[]> wastePositions = new java.util.ArrayList<>();
    private java.util.List<int[]> obstaclePositions = new java.util.ArrayList<>();
    private java.util.List<int[]> waypoints = new java.util.ArrayList<>();
    private java.util.List<int[]> autoPath = new java.util.ArrayList<>();
    private boolean useAutoPath = false;
    private int currentWaypointIndex = 0;
    private int[] dockPosition = {0, 0};
    private boolean returningToDock = false;

    public ControlModule(SensorModule s, NavigationModule n, WasteCollectionModule c, PowerManagementModule p, Dashboard d) {
        sensors = s;
        navigation = n;
        collector = c;
        power = p;
        dashboard = d;
        initializeWasteAndObstacles();
    }

    public void setDashboard(Dashboard d) {
        dashboard = d;
    }

    private void initializeWasteAndObstacles() {
        Random rand = new Random();
        for (int i = 0; i < 20; i++) {
            wastePositions.add(new int[]{rand.nextInt(20), rand.nextInt(20)});
            obstaclePositions.add(new int[]{rand.nextInt(20), rand.nextInt(20)});
        }
    }

    private int cycle = 0;

    public void startOperation() {
        if (!running) {
            running = true;
            paused = false;
            operationThread = new Thread(this::runOperation);
            operationThread.start();
            System.out.println("\n=== Autonomous Water Surface Cleaning Robot ===\n");
            System.out.println("Starting autonomous cleaning operation...\n");
            dashboard.appendLog("Starting autonomous cleaning operation...");
        }
    }

    private void runOperation() {
        while (running) {
            if (!paused) {
                cycle++;
                System.out.println("Cycle " + cycle + ":");
                dashboard.updateCycle(cycle);
                dashboard.appendLog("Cycle " + cycle + ":");

                if (power.isLowBattery() && !returningToDock) {
                    System.out.println("⚠  Low Battery! Returning to dock...");
                    dashboard.appendLog("⚠  Low Battery! Returning to dock...");
                    returningToDock = true;
                    // Continue to next cycle to move towards dock
                } else if (returningToDock) {
                    int currentX = navigation.getX();
                    int currentY = navigation.getY();
                    if (currentX == dockPosition[0] && currentY == dockPosition[1]) {
                        // At dock, recharge
                        navigation.stop();
                        power.recharge();
                        dashboard.updateBattery(power.getBatteryLevel());
                        dashboard.appendLog("Battery fully charged!");
                        returningToDock = false;
                    } else {
                        // Move towards dock
                        moveTowardsDock();
                    }
                }

                // Path following logic
                if (useAutoPath && !autoPath.isEmpty()) {
                    moveTowardsNextWaypoint(autoPath.get(currentWaypointIndex));
                } else if (!waypoints.isEmpty()) {
                    moveTowardsNextWaypoint(waypoints.get(currentWaypointIndex));
                } else {
                    navigation.moveForward();
                    dashboard.appendLog("Navigation: Moving forward...");
                }

                boolean wasteDetected = sensors.detectWaste();
                boolean obstacleDetected = sensors.detectObstacle();
                dashboard.updateSensors(wasteDetected, obstacleDetected);

                if (obstacleDetected) {
                    System.out.println("⚠  Obstacle detected! Turning right to avoid...");
                    dashboard.appendLog("⚠  Obstacle detected! Turning right to avoid...");
                    navigation.turnRight();
                    power.consumePower(5);
                } else if (wasteDetected) {
                    collector.collectWaste();
                    dashboard.updateWaste(collector.getTotalWaste());
                    dashboard.appendLog("Waste Collection: Waste collected! Total waste: " + collector.getTotalWaste());
                    power.consumePower(7);
                } else {
                    System.out.println("No waste detected, continuing...");
                    dashboard.appendLog("No waste detected, continuing...");
                    power.consumePower(3);
                }

                dashboard.updateBattery(power.getBatteryLevel());
                System.out.println("Battery Level: " + power.getBatteryLevel() + "%");
                dashboard.appendLog("Battery Level: " + power.getBatteryLevel() + "%");
                dashboard.appendLog("--------------------------------------");
                dashboard.repaintCanvas();
            }

            try {
                Thread.sleep(800); // simulate time delay
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }
        navigation.stop();
        dashboard.appendLog("Operation stopped.");
        System.out.println("\nCleaning operation stopped.");
        dashboard.appendLog("Cleaning operation stopped.");
    }

    private void moveTowardsNextWaypoint(int[] target) {
        int currentX = navigation.getX();
        int currentY = navigation.getY();
        int targetX = target[0];
        int targetY = target[1];

        if (currentX == targetX && currentY == targetY) {
            // Reached waypoint, move to next
            currentWaypointIndex++;
            if (useAutoPath) {
                if (currentWaypointIndex >= autoPath.size()) {
                    currentWaypointIndex = 0; // Loop back for auto path
                }
            } else {
                if (currentWaypointIndex >= waypoints.size()) {
                    currentWaypointIndex = 0; // Loop back for waypoints
                }
            }
            dashboard.appendLog("Reached waypoint, moving to next...");
            return;
        }

        // Determine direction to target
        int dx = targetX - currentX;
        int dy = targetY - currentY;

        if (dx > 0) {
            navigation.setDirection(0); // right
        } else if (dx < 0) {
            navigation.setDirection(2); // left
        } else if (dy > 0) {
            navigation.setDirection(1); // down
        } else if (dy < 0) {
            navigation.setDirection(3); // up
        }

        navigation.moveForward();
        dashboard.appendLog("Navigation: Moving towards waypoint (" + targetX + "," + targetY + ")...");
    }

    private void moveTowardsDock() {
        int currentX = navigation.getX();
        int currentY = navigation.getY();
        int targetX = dockPosition[0];
        int targetY = dockPosition[1];

        // Determine direction to dock
        int dx = targetX - currentX;
        int dy = targetY - currentY;

        if (dx > 0) {
            navigation.setDirection(0); // right
        } else if (dx < 0) {
            navigation.setDirection(2); // left
        } else if (dy > 0) {
            navigation.setDirection(1); // down
        } else if (dy < 0) {
            navigation.setDirection(3); // up
        }

        navigation.moveForward();
        dashboard.appendLog("Navigation: Moving towards dock (" + targetX + "," + targetY + ")...");
    }

    public void stopOperation() {
        running = false;
        if (operationThread != null) {
            operationThread.interrupt();
        }
    }

    public void pauseOperation() {
        paused = true;
        dashboard.appendLog("Operation paused.");
    }

    public void resumeOperation() {
        paused = false;
        dashboard.appendLog("Operation resumed.");
    }

    public int getCollectedWaste() {
        return collector.getTotalWaste();
    }

    public int getBatteryLevel() {
        return power.getBatteryLevel();
    }

    public int getNavigationX() {
        return navigation.getX();
    }

    public int getNavigationY() {
        return navigation.getY();
    }

    public int getNavigationDirection() {
        return navigation.getDirection();
    }

    public java.util.List<int[]> getWastePositions() {
        return wastePositions;
    }

    public java.util.List<int[]> getObstaclePositions() {
        return obstaclePositions;
    }

    public void addWaypoint(int x, int y) {
        waypoints.add(new int[]{x, y});
        dashboard.repaintCanvas();
    }

    public void clearWaypoints() {
        waypoints.clear();
        currentWaypointIndex = 0;
        dashboard.repaintCanvas();
    }

    public void generateAutoPath() {
        autoPath.clear();
        for (int y = 0; y < 20; y++) {
            if (y % 2 == 0) {
                for (int x = 0; x < 20; x++) {
                    autoPath.add(new int[]{x, y});
                }
            } else {
                for (int x = 19; x >= 0; x--) {
                    autoPath.add(new int[]{x, y});
                }
            }
        }
        useAutoPath = true;
        currentWaypointIndex = 0;
        dashboard.repaintCanvas();
    }

    public void startWaypointNavigation() {
        useAutoPath = false;
        currentWaypointIndex = 0;
    }

    public java.util.List<int[]> getWaypoints() {
        return waypoints;
    }

    public java.util.List<int[]> getAutoPath() {
        return autoPath;
    }

    public boolean isUsingAutoPath() {
        return useAutoPath;
    }
}

// --- Data Logging & Analysis Module ---
class DataLogger {
    public void logData(int totalWaste, int battery) {
        System.out.println("\n=== Cleaning Report ===");
        System.out.println("Total Waste Collected: " + totalWaste);
        System.out.println("Remaining Battery: " + battery + "%");
        System.out.println("Data successfully logged.\n");
    }
}

// --- Graphical Canvas ---
class GraphicalCanvas extends JPanel {
    private ControlModule control;

    public GraphicalCanvas(ControlModule ctrl) {
        this.control = ctrl;
        setPreferredSize(new Dimension(400, 400));
        addMouseListener(new MouseAdapter() {
            @Override
            public void mouseClicked(MouseEvent e) {
                int x = e.getX() / 20;
                int y = e.getY() / 20;
                if (x >= 0 && x < 20 && y >= 0 && y < 20) {
                    control.addWaypoint(x, y);
                }
            }
        });
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Graphics2D g2d = (Graphics2D) g;

        // Draw grid
        g2d.setColor(Color.BLUE);
        for (int i = 0; i <= 20; i++) {
            g2d.drawLine(i * 20, 0, i * 20, 400);
            g2d.drawLine(0, i * 20, 400, i * 20);
        }

        // Draw robot
        g2d.setColor(Color.RED);
        int rx = control.getNavigationX() * 20 + 5;
        int ry = control.getNavigationY() * 20 + 5;
        g2d.fillOval(rx, ry, 10, 10);

        // Draw direction arrow
        int dir = control.getNavigationDirection();
        int ax = rx + 5, ay = ry + 5;
        int ex = ax, ey = ay;
        switch (dir) {
            case 0: ex += 10; break; // right
            case 1: ey += 10; break; // down
            case 2: ex -= 10; break; // left
            case 3: ey -= 10; break; // up
        }
        g2d.drawLine(ax, ay, ex, ey);

        // Draw waste
        g2d.setColor(Color.GREEN);
        for (int[] pos : control.getWastePositions()) {
            g2d.fillOval(pos[0] * 20 + 5, pos[1] * 20 + 5, 10, 10);
        }

        // Draw obstacles
        g2d.setColor(Color.BLACK);
        for (int[] pos : control.getObstaclePositions()) {
            g2d.fillRect(pos[0] * 20 + 2, pos[1] * 20 + 2, 16, 16);
        }

        // Draw waypoints
        g2d.setColor(Color.YELLOW);
        for (int[] pos : control.getWaypoints()) {
            g2d.fillOval(pos[0] * 20 + 5, pos[1] * 20 + 5, 10, 10);
        }

        // Draw auto path
        if (control.isUsingAutoPath()) {
            g2d.setColor(Color.ORANGE);
            for (int[] pos : control.getAutoPath()) {
                g2d.fillOval(pos[0] * 20 + 7, pos[1] * 20 + 7, 6, 6);
            }
        }

        // Draw dock
        g2d.setColor(Color.BLUE);
        g2d.fillRect(0 * 20 + 2, 0 * 20 + 2, 16, 16);
    }
}

// --- Dashboard GUI ---
class Dashboard extends JFrame {
    private JProgressBar batteryBar;
    private JLabel wasteLabel;
    private JLabel cycleLabel;
    private JLabel wasteSensorLabel;
    private JLabel obstacleSensorLabel;
    private JTextArea logArea;
    private JScrollPane logScrollPane;
    private ControlModule control;
    private GraphicalCanvas canvas;

    public Dashboard(ControlModule ctrl) {
        this.control = ctrl;
        setTitle("Water Surface Cleaning Robot Dashboard");
        setSize(800, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout());

        // Top panel for controls
        JPanel controlPanel = new JPanel(new FlowLayout());
        JButton startButton = new JButton("Start");
        JButton stopButton = new JButton("Stop");
        JButton pauseButton = new JButton("Pause");
        JButton resumeButton = new JButton("Resume");
        JButton autoPathButton = new JButton("Auto Path");
        JButton clearWaypointsButton = new JButton("Clear Waypoints");

        startButton.addActionListener(e -> control.startOperation());
        stopButton.addActionListener(e -> control.stopOperation());
        pauseButton.addActionListener(e -> control.pauseOperation());
        resumeButton.addActionListener(e -> control.resumeOperation());
        autoPathButton.addActionListener(e -> control.generateAutoPath());
        clearWaypointsButton.addActionListener(e -> control.clearWaypoints());

        controlPanel.add(startButton);
        controlPanel.add(stopButton);
        controlPanel.add(pauseButton);
        controlPanel.add(resumeButton);
        controlPanel.add(autoPathButton);
        controlPanel.add(clearWaypointsButton);

        add(controlPanel, BorderLayout.NORTH);

        // Center panel: graphical canvas and status
        JPanel centerPanel = new JPanel(new BorderLayout());
        canvas = new GraphicalCanvas(control);
        centerPanel.add(canvas, BorderLayout.CENTER);

        JPanel statusPanel = new JPanel(new GridLayout(2, 2));
        batteryBar = new JProgressBar(0, 100);
        batteryBar.setValue(100);
        batteryBar.setStringPainted(true);
        batteryBar.setString("Battery: 100%");
        statusPanel.add(new JLabel("Battery Level:"));
        statusPanel.add(batteryBar);

        wasteLabel = new JLabel("Waste Collected: 0");
        statusPanel.add(wasteLabel);

        cycleLabel = new JLabel("Current Cycle: 0");
        statusPanel.add(cycleLabel);

        centerPanel.add(statusPanel, BorderLayout.SOUTH);
        add(centerPanel, BorderLayout.CENTER);

        // Bottom panel: sensors and logs
        JPanel bottomPanel = new JPanel(new BorderLayout());

        JPanel sensorPanel = new JPanel(new GridLayout(1, 2));
        wasteSensorLabel = new JLabel("Waste Detected: No");
        sensorPanel.add(wasteSensorLabel);

        obstacleSensorLabel = new JLabel("Obstacle Detected: No");
        sensorPanel.add(obstacleSensorLabel);

        bottomPanel.add(sensorPanel, BorderLayout.NORTH);

        logArea = new JTextArea(10, 50);
        logArea.setEditable(false);
        logScrollPane = new JScrollPane(logArea);
        bottomPanel.add(logScrollPane, BorderLayout.SOUTH);

        add(bottomPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    public void updateBattery(int level) {
        SwingUtilities.invokeLater(() -> {
            batteryBar.setValue(level);
            batteryBar.setString("Battery: " + level + "%");
        });
    }

    public void updateWaste(int waste) {
        SwingUtilities.invokeLater(() -> wasteLabel.setText("Waste Collected: " + waste));
    }

    public void updateCycle(int cycle) {
        SwingUtilities.invokeLater(() -> cycleLabel.setText("Current Cycle: " + cycle));
    }

    public void updateSensors(boolean wasteDetected, boolean obstacleDetected) {
        SwingUtilities.invokeLater(() -> {
            wasteSensorLabel.setText("Waste Detected: " + (wasteDetected ? "Yes" : "No"));
            obstacleSensorLabel.setText("Obstacle Detected: " + (obstacleDetected ? "Yes" : "No"));
        });
    }

    public void appendLog(String message) {
        SwingUtilities.invokeLater(() -> {
            logArea.append(message + "\n");
            logArea.setCaretPosition(logArea.getDocument().getLength());
        });
    }

    public void repaintCanvas() {
        SwingUtilities.invokeLater(() -> canvas.repaint());
    }
}

// --- Main application class (public) ---
public class Main {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            SensorModule sensor = new SensorModule();
            NavigationModule navigation = new NavigationModule();
            WasteCollectionModule collector = new WasteCollectionModule();
            PowerManagementModule power = new PowerManagementModule();

            ControlModule control = new ControlModule(sensor, navigation, collector, power, null);
            Dashboard dashboard = new Dashboard(control);

            // Set dashboard in control after creation
            control.setDashboard(dashboard);

            DataLogger logger = new DataLogger();

            // Auto-start for testing low battery logic
            control.startOperation();

            // logger.logData(control.getCollectedWaste(), control.getBatteryLevel()); // Optional, can be called on stop
        });
    }
}
