Because fuck repl.it

(def grid1 '[
             [0 0 0]
             [0 0 0]
             [0 1 0]
             [0 0 0]
             ])

(def cardinals 
  '{north (1 0), south (-1 0), east (0 1), west (0 -1)})

(defn turn [direction]
  (cond
    (= direction 'north)
    'east
    (= direction 'east)
    'south
    (= direction 'south)
    'west
    (= direction 'west)
    'north))

(defn move [direction cord]
  (list (+ (first direction) (first cord)) (+ (last direction) (last cord))))

(defn lmg [details]
  (let [direction (nth details 0)
       current (nth details 1)
       target (nth details 2)
       grid (nth details 3)]
    (list (direction (move (cardinals direction) current) target grid) 
          ((turn direction) current target grid))))

(def d '(north (2 2) (5 5) grid1))

(defn path [direction current target grid]
  (breadth-search (direction current target grid)))

