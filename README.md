package main

import "fmt"

// FossilCar struct
type FossilCar struct {
	Name                 string
	TankCapacity         int
	CurrentFuel          float64
	FuelConsumption100Km float64
	PricePerLiter        float64
}

// ElectricCar struct
type ElectricCar struct {
	Name            string
	BatteryCapacity int
	CurrentLevel    float64
	FullRange       int
	PricePerKWh     float64
}

// Vehicle interface
type Vehicle interface {
	LoadFull() float64
	Drive(distance float64) float64
}

// --- FossilCar methods ---

func (c *FossilCar) LoadFull() float64 {
	needed := float64(c.TankCapacity) - c.CurrentFuel
	cost := needed * c.PricePerLiter
	c.CurrentFuel = float64(c.TankCapacity)
	return cost
}

func (c *FossilCar) Drive(distance float64) float64 {
	fuelNeeded := (distance / 100.0) * c.FuelConsumption100Km
	if fuelNeeded > c.CurrentFuel {
		return 0
	}
	c.CurrentFuel -= fuelNeeded
	return fuelNeeded * c.PricePerLiter
}

// --- ElectricCar methods ---

func (c *ElectricCar) LoadFull() float64 {
	needed := float64(c.BatteryCapacity) - c.CurrentLevel
	cost := needed * c.PricePerKWh
	c.CurrentLevel = float64(c.BatteryCapacity)
	return cost
}

func (c *ElectricCar) Drive(distance float64) float64 {
	// kWh per km = BatteryCapacity / FullRange
	kWhPerKm := float64(c.BatteryCapacity) / float64(c.FullRange)
	energyNeeded := distance * kWhPerKm
	if energyNeeded > c.CurrentLevel {
		return 0
	}
	c.CurrentLevel -= energyNeeded
	return energyNeeded * c.PricePerKWh
}

// --- driveAllVehicles function ---

func driveAllVehicles(vehicles []Vehicle, distance float64) float64 {
	total := 0.0
	for _, v := range vehicles {
		total += v.Drive(distance)
	}
	return total
}

// --- Main ---

func main() {
	fossil := &FossilCar{
		Name:                 "Toyota",
		TankCapacity:         60,
		CurrentFuel:          60,
		FuelConsumption100Km: 8.0,
		PricePerLiter:        1.5,
	}

	electric := &ElectricCar{
		Name:            "Tesla",
		BatteryCapacity: 100,
		CurrentLevel:    100,
		FullRange:       500,
		PricePerKWh:     0.2,
	}

	vehicles := []Vehicle{fossil, electric}

	totalCost := driveAllVehicles(vehicles, 150.0)
	fmt.Printf("Total cost for driving %.2f km: %.2f\n", 150.0, totalCost)
}
