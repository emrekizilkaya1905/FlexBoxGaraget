# Flexbox Parking Garage

This HTML and CSS exercise uses Flexbox to arrange eight parking spots in rows and center a car in each spot.

![Eight cars in two rows of four parking spots on a navy background](./resultat.png)

## Responsive layout

On narrower screens, the parking spots wrap into fewer columns. In this example, the eight cars fit into four centered rows of two.

![Eight cars arranged in two columns on a narrow screen](./responsive.png)

## How to run

Open [övning1.html](./övning1.html) in a browser. Keep [garage-flex.css](./garage-flex.css) in the same folder. Resize the browser window to see how the cars move to new rows.

## How the layout works

- The garage is centered on the page and has a maximum width of 800px.
- The garage floor uses `display: flex` and `flex-wrap: wrap`. Each spot starts at 160px wide and moves to the next row when there is too little space.
- `gap: 16px` keeps the spacing between rows and columns equal.
- Each parking spot is also a flex container. `justify-content: center` centers the car horizontally, and `align-items: center` centers it vertically.
