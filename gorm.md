### 注册

> config/app.go

```golang
package config

import (
    // ...others
	"github.com/DoNewsCode/core/di"
	"github.com/DoNewsCode/core/otgorm"
)

var (
	Providers = []di.Deps{
        // ...others
		otgorm.Providers(), // register gorm providers
	}

	// Register modules
	Modules = []interface{}{
        // ...others
		otgorm.New, // gorm module
	}
// ...others
)

```

### 使用

> app/kernel/kernel.go

```golang
package kernel

import (
	"github.com/DoNewsCode/core/otgorm"
	"github.com/google/wire"
)

type Kernel struct {
}

// Seeders
func (k Kernel) ProvideSeed() []*otgorm.Seed {
	panic("implement me")
}

// Migrations
func (k Kernel) ProvideMigration() []*otgorm.Migration {
	panic("implement me")
}

var kernelSet = wire.NewSet(
	wire.Struct(new(Kernel), "*"),
)

```

