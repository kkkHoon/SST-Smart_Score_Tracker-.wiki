
> Before Start

Since the color and size of the pool table, the size of the ball, and the position of the camera may be different, some settings are required before starting. You only need to set this up once.
1. Pool table color setting
```
def usingBoard(image, color="blue"):
    '''
    :param image:
        The image is a BGR frame of input video.

    :param color:
        The color means the color of board.
        The blue, green value is stored for use.
        default : "blue"

    :return board, mask:
        Returns a list of coordinate values of each vertex of the rectangle
        recognized by the billiard table.

        Returns the color mask of the pool table color to detect the pool table.
    '''
```

By default, the pool table is set to blue. If you are using a green billiard table, you can change the default value.



2. Pool table boundary setting
```
def init(w, h, p_w, p_h):
    '''
    :param w:
        Input frame's width
    :param h:
        Input frame's height
    :param p_w:
        Padding Width value
        default: 18
    :param p_h:
        Padding Height value
        default: 16
    :return NULL:
        return NULL
    '''
```
The value may vary depending on the size of the billiard table, the size of the ball, and the location of the camera.
