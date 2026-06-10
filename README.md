# R25EJ100
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define ROWS 20
#define COLS 40
#define MAX_SHAPES 100

typedef enum {
    SHAPE_LINE = 1,
    SHAPE_RECTANGLE,
    SHAPE_CIRCLE,
    SHAPE_TRIANGLE
} ShapeType;

typedef struct {
    int x1, y1, x2, y2;
} LineData;

typedef struct {
    int x, y, width, height;
} RectData;

typedef struct {
    int xc, yc, r;
} CircleData;

typedef struct {
    int x1, y1, x2, y2, x3, y3;
} TriangleData;

typedef struct {
    int id;
    ShapeType type;
    union {
        LineData line;
        RectData rect;
        CircleData circle;
        TriangleData triangle;
    } data;
    int active;
} Shape;

// Global state
Shape shapes[MAX_SHAPES];
int num_shapes = 0;
int next_id = 1;
char picture[ROWS][COLS];

// Helper to safely read an integer from user input within a specific range
int read_int_safe(const char *prompt, int min_val, int max_val) {
    char buf[128];
    int val;
    while (1) {
        printf("%s", prompt);
        if (fgets(buf, sizeof(buf), stdin) == NULL) {
            printf("Error reading input. Try again.\n");
            continue;
        }
        
        // Strip trailing newline character
        buf[strcspn(buf, "\n")] = '\0';
        
        // Skip empty inputs
        if (strlen(buf) == 0) {
            continue;
        }
        
        char *endptr;
        val = (int)strtol(buf, &endptr, 10);
        if (*endptr != '\0') {
            printf("Invalid integer format. Please enter a valid integer.\n");
            continue;
        }
        
        if (val < min_val || val > max_val) {
            printf("Value out of bounds. Must be between %d and %d.\n", min_val, max_val);
            continue;
        }
        
        return val;
    }
}

// Clear the character grid back to empty state '_'
void clear_picture(char pic[ROWS][COLS]) {
    for (int r = 0; r < ROWS; r++) {
        for (int c = 0; c < COLS; c++) {
            pic[r][c] = '_';
        }
    }
}

// Draw a line using Bresenham's line drawing algorithm
void draw_line(char pic[ROWS][COLS], int x1, int y1, int x2, int y2) {
    int dx = abs(x2 - x1), sx = x1 < x2 ? 1 : -1;
    int dy = -abs(y2 - y1), sy = y1 < y2 ? 1 : -1;
    int err = dx + dy, e2;
    
    while (1) {
        if (x1 >= 0 && x1 < COLS && y1 >= 0 && y1 < ROWS) {
            pic[y1][x1] = '*';
        }
        if (x1 == x2 && y1 == y2) break;
        e2 = 2 * err;
        if (e2 >= dy) { err += dy; x1 += sx; }
        if (e2 <= dx) { err += dx; y1 += sy; }
    }
}

// Draw an outlined rectangle
void draw_rectangle(char pic[ROWS][COLS], int x, int y, int width, int height) {
    if (width <= 0 || height <= 0) return;
    
    // Draw top and bottom horizontal lines
    for (int i = x; i < x + width; i++) {
        if (i >= 0 && i < COLS) {
            if (y >= 0 && y < ROWS) pic[y][i] = '*';
            if (y + height - 1 >= 0 && y + height - 1 < ROWS) pic[y + height - 1][i] = '*';
        }
    }
    // Draw left and right vertical lines
    for (int j = y; j < y + height; j++) {
        if (j >= 0 && j < ROWS) {
            if (x >= 0 && x < COLS) pic[j][x] = '*';
            if (x + width - 1 >= 0 && x + width - 1 < COLS) pic[j][x + width - 1] = '*';
        }
    }
}

// Plot symmetric points for circle drawing
void draw_circle_points(char pic[ROWS][COLS], int xc, int yc, int x, int y) {
    int px[8] = {xc + x, xc - x, xc + x, xc - x, xc + y, xc - y, xc + y, xc - y};
    int py[8] = {yc + y, yc + y, yc - y, yc - y, yc + x, yc + x, yc - x, yc - x};
    for (int i = 0; i < 8; i++) {
        if (px[i] >= 0 && px[i] < COLS && py[i] >= 0 && py[i] < ROWS) {
            pic[py[i]][px[i]] = '*';
        }
    }
}

// Draw a circle using Midpoint (Bresenham's) circle algorithm
void draw_circle(char pic[ROWS][COLS], int xc, int yc, int r) {
    if (r < 0) return;
    int x = 0;
    int y = r;
    int d = 3 - 2 * r;
    draw_circle_points(pic, xc, yc, x, y);
    while (y >= x) {
        x++;
        if (d > 0) {
            y--;
            d = d + 4 * (x - y) + 10;
        } else {
            d = d + 4 * x + 6;
        }
        draw_circle_points(pic, xc, yc, x, y);
    }
}

// Draw a triangle by connecting three vertices with line segments
void draw_triangle(char pic[ROWS][COLS], int x1, int y1, int x2, int y2, int x3, int y3) {
    draw_line(pic, x1, y1, x2, y2);
    draw_line(pic, x2, y2, x3, y3);
    draw_line(pic, x3, y3, x1, y1);
}

// Re-render all active shapes onto the 2D character grid
void render_picture(char pic[ROWS][COLS]) {
    clear_picture(pic);
    for (int i = 0; i < num_shapes; i++) {
        if (!shapes[i].active) continue;
        switch (shapes[i].type) {
            case SHAPE_LINE:
                draw_line(pic, shapes[i].data.line.x1, shapes[i].data.line.y1,
                               shapes[i].data.line.x2, shapes[i].data.line.y2);
                break;
            case SHAPE_RECTANGLE:
                draw_rectangle(pic, shapes[i].data.rect.x, shapes[i].data.rect.y,
                                    shapes[i].data.rect.width, shapes[i].data.rect.height);
                break;
            case SHAPE_CIRCLE:
                draw_circle(pic, shapes[i].data.circle.xc, shapes[i].data.circle.yc,
                                 shapes[i].data.circle.r);
                break;
            case SHAPE_TRIANGLE:
                draw_triangle(pic, shapes[i].data.triangle.x1, shapes[i].data.triangle.y1,
                                   shapes[i].data.triangle.x2, shapes[i].data.triangle.y2,
                                   shapes[i].data.triangle.x3, shapes[i].data.triangle.y3);
                break;
        }
    }
}

// Display the character grid to the console with neat border indices
void display_picture(char pic[ROWS][COLS]) {
    // Print column indices (tens digit spaced out)
    printf("     ");
    for (int x = 0; x < COLS; x++) {
        if (x % 5 == 0) {
            printf("%d", x / 10);
        } else {
            printf(" ");
        }
        printf(" ");
    }
    printf("\n");
    
    // Print column indices (ones digit spaced out)
    printf("     ");
    for (int x = 0; x < COLS; x++) {
        if (x % 5 == 0) {
            printf("%d", x % 10);
        } else {
            printf(".");
        }
        printf(" ");
    }
    printf("\n");
    
    // Print top border line
    printf("    +");
    for (int x = 0; x < COLS; x++) {
        printf("--");
    }
    printf("+\n");
    
    // Print rows
    for (int y = 0; y < ROWS; y++) {
        printf("%3d | ", y);
        for (int x = 0; x < COLS; x++) {
            printf("%c ", pic[y][x]);
        }
        printf("|\n");
    }
    
    // Print bottom border line
    printf("    +");
    for (int x = 0; x < COLS; x++) {
        printf("--");
    }
    printf("+\n");
}

// Print detailed text parameters for a single shape
void print_shape_details(Shape s) {
    switch (s.type) {
        case SHAPE_LINE:
            printf("Line: (%d, %d) to (%d, %d)", s.data.line.x1, s.data.line.y1, s.data.line.x2, s.data.line.y2);
            break;
        case SHAPE_RECTANGLE:
            printf("Rectangle: top-left (%d, %d), size %dx%d", s.data.rect.x, s.data.rect.y, s.data.rect.width, s.data.rect.height);
            break;
        case SHAPE_CIRCLE:
            printf("Circle: center (%d, %d), radius %d", s.data.circle.xc, s.data.circle.yc, s.data.circle.r);
            break;
        case SHAPE_TRIANGLE:
            printf("Triangle: vertices (%d, %d), (%d, %d), (%d, %d)", 
                   s.data.triangle.x1, s.data.triangle.y1, 
                   s.data.triangle.x2, s.data.triangle.y2, 
                   s.data.triangle.x3, s.data.triangle.y3);
            break;
    }
}

// Print list of all currently active shapes in vector storage
void list_shapes() {
    int found = 0;
    printf("\n=== Active Objects ===\n");
    for (int i = 0; i < num_shapes; i++) {
        if (shapes[i].active) {
            printf("[%d] ", shapes[i].id);
            print_shape_details(shapes[i]);
            printf("\n");
            found = 1;
        }
    }
    if (!found) {
        printf("No active objects in the picture.\n");
    }
}

// Find index of a shape in global array using its user-facing ID
int find_shape_index_by_id(int id) {
    for (int i = 0; i < num_shapes; i++) {
        if (shapes[i].active && shapes[i].id == id) {
            return i;
        }
    }
    return -1;
}

// Menu action: Add a shape
void add_shape() {
    if (num_shapes >= MAX_SHAPES) {
        printf("Cannot add more shapes. Max capacity of %d reached.\n", MAX_SHAPES);
        return;
    }
    
    printf("\n--- Add Object ---\n");
    printf("1. Line\n");
    printf("2. Rectangle\n");
    printf("3. Circle\n");
    printf("4. Triangle\n");
    
    int choice = read_int_safe("Select shape type (1-4): ", 1, 4);
    Shape s;
    s.id = next_id++;
    s.type = (ShapeType)choice;
    s.active = 1;
    
    switch (s.type) {
        case SHAPE_LINE:
            s.data.line.x1 = read_int_safe("Enter X1 (0 to 39): ", 0, COLS - 1);
            s.data.line.y1 = read_int_safe("Enter Y1 (0 to 19): ", 0, ROWS - 1);
            s.data.line.x2 = read_int_safe("Enter X2 (0 to 39): ", 0, COLS - 1);
            s.data.line.y2 = read_int_safe("Enter Y2 (0 to 19): ", 0, ROWS - 1);
            break;
        case SHAPE_RECTANGLE:
            s.data.rect.x = read_int_safe("Enter top-left X (0 to 39): ", 0, COLS - 1);
            s.data.rect.y = read_int_safe("Enter top-left Y (0 to 19): ", 0, ROWS - 1);
            s.data.rect.width = read_int_safe("Enter width (1 to 40): ", 1, COLS);
            s.data.rect.height = read_int_safe("Enter height (1 to 20): ", 1, ROWS);
            break;
        case SHAPE_CIRCLE:
            s.data.circle.xc = read_int_safe("Enter center X (0 to 39): ", 0, COLS - 1);
            s.data.circle.yc = read_int_safe("Enter center Y (0 to 19): ", 0, ROWS - 1);
            s.data.circle.r = read_int_safe("Enter radius (0 to 40): ", 0, COLS);
            break;
        case SHAPE_TRIANGLE:
            s.data.triangle.x1 = read_int_safe("Enter X1 (0 to 39): ", 0, COLS - 1);
            s.data.triangle.y1 = read_int_safe("Enter Y1 (0 to 19): ", 0, ROWS - 1);
            s.data.triangle.x2 = read_int_safe("Enter X2 (0 to 39): ", 0, COLS - 1);
            s.data.triangle.y2 = read_int_safe("Enter Y2 (0 to 19): ", 0, ROWS - 1);
            s.data.triangle.x3 = read_int_safe("Enter X3 (0 to 39): ", 0, COLS - 1);
            s.data.triangle.y3 = read_int_safe("Enter Y3 (0 to 19): ", 0, ROWS - 1);
            break;
    }
    
    shapes[num_shapes++] = s;
    printf("Object added successfully with ID [%d].\n", s.id);
}

// Menu action: Delete a shape
void delete_shape() {
    list_shapes();
    
    int has_active = 0;
    for (int i = 0; i < num_shapes; i++) {
        if (shapes[i].active) {
            has_active = 1;
            break;
        }
    }
    if (!has_active) return;
    
    int id = read_int_safe("Enter the ID of the object to delete: ", 1, next_id - 1);
    int idx = find_shape_index_by_id(id);
    if (idx == -1) {
        printf("Object with ID [%d] not found.\n", id);
        return;
    }
    
    shapes[idx].active = 0;
    printf("Object [%d] deleted successfully.\n", id);
}

// Menu action: Modify a shape
void modify_shape() {
    list_shapes();
    
    int has_active = 0;
    for (int i = 0; i < num_shapes; i++) {
        if (shapes[i].active) {
            has_active = 1;
            break;
        }
    }
    if (!has_active) return;
    
    int id = read_int_safe("Enter the ID of the object to modify: ", 1, next_id - 1);
    int idx = find_shape_index_by_id(id);
    if (idx == -1) {
        printf("Object with ID [%d] not found.\n", id);
        return;
    }
    
    printf("Modifying object [%d] (", id);
    print_shape_details(shapes[idx]);
    printf("):\n");
    
    switch (shapes[idx].type) {
        case SHAPE_LINE:
            shapes[idx].data.line.x1 = read_int_safe("Enter new X1 (0 to 39): ", 0, COLS - 1);
            shapes[idx].data.line.y1 = read_int_safe("Enter new Y1 (0 to 19): ", 0, ROWS - 1);
            shapes[idx].data.line.x2 = read_int_safe("Enter new X2 (0 to 39): ", 0, COLS - 1);
            shapes[idx].data.line.y2 = read_int_safe("Enter new Y2 (0 to 19): ", 0, ROWS - 1);
            break;
        case SHAPE_RECTANGLE:
            shapes[idx].data.rect.x = read_int_safe("Enter new top-left X (0 to 39): ", 0, COLS - 1);
            shapes[idx].data.rect.y = read_int_safe("Enter new top-left Y (0 to 19): ", 0, ROWS - 1);
            shapes[idx].data.rect.width = read_int_safe("Enter new width (1 to 40): ", 1, COLS);
            shapes[idx].data.rect.height = read_int_safe("Enter new height (1 to 20): ", 1, ROWS);
            break;
        case SHAPE_CIRCLE:
            shapes[idx].data.circle.xc = read_int_safe("Enter new center X (0 to 39): ", 0, COLS - 1);
            shapes[idx].data.circle.yc = read_int_safe("Enter new center Y (0 to 19): ", 0, ROWS - 1);
            shapes[idx].data.circle.r = read_int_safe("Enter new radius (0 to 40): ", 0, COLS);
            break;
        case SHAPE_TRIANGLE:
            shapes[idx].data.triangle.x1 = read_int_safe("Enter new X1 (0 to 39): ", 0, COLS - 1);
            shapes[idx].data.triangle.y1 = read_int_safe("Enter new Y1 (0 to 19): ", 0, ROWS - 1);
            shapes[idx].data.triangle.x2 = read_int_safe("Enter new X2 (0 to 39): ", 0, COLS - 1);
            shapes[idx].data.triangle.y2 = read_int_safe("Enter new Y2 (0 to 19): ", 0, ROWS - 1);
            shapes[idx].data.triangle.x3 = read_int_safe("Enter new X3 (0 to 39): ", 0, COLS - 1);
            shapes[idx].data.triangle.y3 = read_int_safe("Enter new Y3 (0 to 19): ", 0, ROWS - 1);
            break;
    }
    
    printf("Object [%d] modified successfully.\n", id);
}

int main() {
    clear_picture(picture);
    
    printf("===========================================\n");
    printf("      2D Character Graphics Editor         \n");
    printf("===========================================\n");
    printf("Canvas size: %d columns x %d rows\n", COLS, ROWS);
    printf("Shapes are rendered using '*' and background using '_'\n");
    
    while (1) {
        printf("\n--- Main Menu ---\n");
        printf("1. Add object\n");
        printf("2. Delete object\n");
        printf("3. Modify object\n");
        printf("4. Display picture\n");
        printf("5. List objects\n");
        printf("6. Exit\n");
        
        int choice = read_int_safe("Select menu option (1-6): ", 1, 6);
        
        switch (choice) {
            case 1:
                add_shape();
                render_picture(picture);
                display_picture(picture);
                break;
            case 2:
                delete_shape();
                render_picture(picture);
                display_picture(picture);
                break;
            case 3:
                modify_shape();
                render_picture(picture);
                display_picture(picture);
                break;
            case 4:
                render_picture(picture);
                display_picture(picture);
                break;
            case 5:
                list_shapes();
                break;
            case 6:
                printf("Exiting Graphics Editor. Goodbye!\n");
                return 0;
        }
    }
}
