import pandas as pd
print('1: Weight comparison on different planets')
print('2: Planet Database')
choice = input('Enter a number  1-2: ')
if choice == '1':
    def get_weight():
        weight = float(input('enter your earth weight: '))
        planet = input('Enter planet: ').lower()
        match planet:
                case 'mars':
                    new_weight = (weight * .38)
                    return(f'Your weight on {planet.capitalize()} is {new_weight:.2f} Ibs')
                case 'venus':
                    new_weight =(weight * .91)
                    return(f'Your weight on {planet.capitalize()} is {new_weight:.2f} Ibs')
                case'mercury':
                    new_weight = (weight * .38)
                    return(f'Your weight on {planet.capitalize()} is {new_weight:.2f} Ibs')
                case 'jupiter':
                 new_weight = (weight * 2.34)
                 return(f'Your weight on {planet.capitalize()} is {new_weight:.2f} Ibs')
                case 'saturn':
                    new_weight = (weight * 1.06)
                    return (f'Your weight on {planet.capitalize()} is {new_weight:.2f} Ibs')
                case 'uranus':
                    new_weight = (weight * .92)
                    return (f'Your weight on {planet.capitalize()} is {new_weight:.2f} Ibs')
                case'neptune':
                    new_weight = (weight * 1.19)
                    return (f'Your weight on {planet.capitalize()} is {new_weight:.2f} Ibs')
    print(get_weight())
elif choice == '2':
    df = pd.DataFrame({
        'Planet': ['Mercury','Venus', 'Mars', 'Jupiter' , 'Saturn' , 'Uranus' ,  'Neptune' ],
        'Mass' : [ 3.3011,      4.8675,     6.4171,   1.8982,       5.6834,       8.6810,     1.0241     ],
        'Type' : ['Solid',   'Solid', 'Solid', 'Gas Giant', 'Gas Giant','Ice Giant', 'Ice Giant'],
    })
    print(df)
