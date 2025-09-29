# estimate-calculator
## Mini-challenge implementation

def estimate_crew(volume_cuft, bulky_count, stair_flights, long_distance):

    crew = 2
    if volume_cuft > 480:
        crew += 1
    crew += bulky_count // 2
    if stair_flights >= 3:
        crew += 1
    if long_distance:
        crew += 1
    return crew

print(estimate_crew(550, 3, 2, False))

## output
4
