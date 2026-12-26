<script setup lang="ts">
import { computed, ref } from "vue";
import { FOIS_MAX, niveauAtteint, ordinal, type SuiteEtudes } from "../../../core/circulaireFaluche";
import { ANNEES_MAX, SUITE_MAX, sigleAnnee } from "../../../core/cursus";
import { DRAPEAUX } from "../../../core/drapeaux";
import { estEnLettres, FILIERES, RATTACHEMENTS, SPECIALITES } from "../../../core/filieres";
import type { AutresEtudes, Etudes, SignesAnnee } from "../../../core/reponsesFaluche";
import NombreInsigne from "./NombreInsigne.vue";

/** Études dans une filière : celles du baptême, ou d'autres. */
const etudes = defineModel<Etudes | AutresEtudes>({ required: true });
const props = defineProps<{
    /** Place de ces études dans le parcours, si la filière est choisie. */
    suite?: SuiteEtudes;
    libelle: string;
}>();

const filiere = computed(() => FILIERES[etudes.value.filiere]);
const enDouble = computed(() => "quand" in etudes.value && etudes.value.quand === "double");
const debut = computed(() => props.suite?.debut ?? 1);
const derniere = computed(() => (etudes.value.annee ? Math.max(debut.value, etudes.value.annee) : 0));

const filieres = [
    { type: "subheader", title: "Santé et social" },
    ...choixFilieres(true),
    { type: "subheader", title: "Autres filières" },
    ...choixFilieres(false),
];
function choixFilieres(sante: boolean) {
    return Object.entries(FILIERES)
        .filter(([, f]) => !!f.sante === sante)
        .map(([value, { nom }]) => ({ title: nom, value }));
}
const specialites = [
    { title: "Non affichée", value: "" },
    ...Object.entries(SPECIALITES).map(([value, nom]) => ({ title: `${nom} (${value})`, value })),
    { title: "Autre (initiales)", value: "autre" },
];
const rattachements = RATTACHEMENTS.map((value) => ({ title: FILIERES[value].nom, value }));

const entrees = computed(() =>
    filiere.value.cycles.map(({ nom }, value) => ({ title: value ? nom : `${nom} (début)`, value })),
);
const nomAnnee = (annee: number) => {
    const sigle = sigleAnnee(filiere.value, annee);
    return `${ordinal(annee)} année${sigle && ` (${sigle})`}`;
};
const annees = computed(() => {
    const choix = Array.from({ length: ANNEES_MAX - debut.value + 1 }, (_, i) => debut.value + i);
    const habituelles = choix.filter((annee) => annee <= Math.max(debut.value, filiere.value.duree));
    const enPlus = choix.slice(habituelles.length);
    const item = (value: number) => ({ title: nomAnnee(value), value });
    return [
        ...habituelles.map(item),
        { type: "subheader", title: "Au-delà de la durée habituelle" },
        ...enPlus.map(item),
    ];
});
/** Années déjà débutées. */
const faites = computed(() =>
    Array.from({ length: Math.max(0, derniere.value - debut.value + 1) }, (_, i) => debut.value + i),
);
/** Années déjà débutées, ou validées par une équivalence. */
const validees = computed(() => {
    const annees: number[] = [];
    let fin = derniere.value;
    for (let annee = debut.value; annee <= fin; annee++) {
        annees.push(annee);
        fin = Math.max(fin, niveauAtteint(annee, etudes.value.signes[annee] ?? {}));
    }
    return annees;
});

function changerFiliere(cle: string) {
    const { duree } = FILIERES[cle];
    Object.assign(etudes.value, { filiere: cle, entree: 0, annee: Math.min(etudes.value.annee, duree) });
}

const fois = (annee: number) => etudes.value.fois[annee] ?? 1;
const refaire = (annee: number) => (etudes.value.fois[annee] = (fois(annee) % FOIS_MAX) + 1);

const SIGNES: {
    cle: Exclude<keyof SignesAnnee, "etranger" | "sabbatique" | "equivalences" | "niveau">;
    nom: string;
}[] = [
    { cle: "major", nom: "Major de promotion" },
    { cle: "rattrapage", nom: "Obtenue aux rattrapages" },
    { cle: "alternance", nom: "En alternance" },
    { cle: "equivalence", nom: "Validée par équivalence" },
    { cle: "perte", nom: "Faluche perdue ou volée" },
    { cle: "quille", nom: "Service militaire ou civique" },
];
const pays = [{ title: "Non", value: "" }, ...Object.keys(DRAPEAUX).map((nom) => ({ title: nom, value: nom }))];
const anneeVoulue = ref(0);
/** Année dont on choisit les signes. */
const anneeSignes = computed({
    get: () => (faites.value.includes(anneeVoulue.value) ? anneeVoulue.value : derniere.value),
    set: (annee) => (anneeVoulue.value = annee),
});
const signes = computed(() => etudes.value.signes[anneeSignes.value] ?? {});
const noter = (signe: SignesAnnee, annee = anneeSignes.value) =>
    (etudes.value.signes[annee] = { ...etudes.value.signes[annee], ...signe });
const anneesSignes = computed(() =>
    faites.value.map((value) => {
        const { sabbatique: _s, equivalences: _e, niveau: _n, ...notes } = etudes.value.signes[value] ?? {};
        const nombre = Object.values(notes).filter(Boolean).length;
        const suite = nombre ? `, ${nombre} signe${nombre > 1 ? "s" : ""}` : "";
        return { title: nomAnnee(value) + suite, value };
    }),
);

const suiteVoulue = ref(0);
const suiteDe = (annee: number) => etudes.value.signes[annee] ?? {};
/** Année que suivent des années sabbatiques ou une équivalence : celle qui en a déjà, sinon la dernière. */
const anneeSuite = computed({
    get: () => {
        if (validees.value.includes(suiteVoulue.value)) return suiteVoulue.value;
        const notee = validees.value.find((annee) => suiteDe(annee).sabbatique || suiteDe(annee).equivalences);
        return notee ?? derniere.value;
    },
    set: (annee) => (suiteVoulue.value = annee),
});
const suivante = computed(() => suiteDe(anneeSuite.value));
/** Une équivalence de trois ans après une L1 ratée valide la licence : on propose la fin d'un cycle. */
function noterEquivalence(equivalences: number) {
    const finCycle = (annee: number) => filiere.value.cycles.some(({ a }) => a === annee);
    const suivie = anneeSuite.value + equivalences;
    const depuisLeDebut = debut.value + equivalences - 1;
    const refaite = !finCycle(suivie) && finCycle(depuisLeDebut) && depuisLeDebut >= anneeSuite.value;
    noter({ equivalences, niveau: refaite ? depuisLeDebut : Math.min(ANNEES_MAX, suivie) }, anneeSuite.value);
}
const choixAnnees = (annees: number[]) => annees.map((value) => ({ title: nomAnnee(value), value }));
const niveaux = computed(() =>
    choixAnnees(
        Array.from({ length: (suivante.value.equivalences ?? 0) + 1 }, (_, i) => anneeSuite.value + i).filter(
            (annee) => annee <= ANNEES_MAX,
        ),
    ),
);
</script>

<template>
    <div class="etudes">
        <v-autocomplete
            :model-value="etudes.filiere || null"
            :items="filieres"
            :label="libelle"
            class="etudes__large"
            @update:model-value="(cle) => cle && changerFiliere(cle)"
        />
        <template v-if="filiere">
            <v-select
                v-if="filiere.rattache"
                v-model="etudes.rattachement"
                :items="rattachements"
                label="Discipline ou UFR de rattachement"
                class="etudes__large"
            />
            <v-text-field
                v-if="filiere.regiment"
                v-model="etudes.regiment"
                label="Initiales du régiment"
                maxlength="5"
                class="etudes__large"
            />
            <v-checkbox
                v-if="estEnLettres(filiere) && !enDouble"
                v-model="etudes.lettres"
                true-value="petites"
                false-value=""
                label="Petites lettres, pour gagner de la place"
                class="etudes__large"
            />
            <template v-if="filiere.specialite">
                <v-select v-model="etudes.specialite" :items="specialites" label="Spécialité" class="etudes__large" />
                <v-text-field
                    v-if="etudes.specialite === 'autre'"
                    v-model="etudes.specialiteInitiales"
                    label="Initiales de la spécialité"
                    maxlength="5"
                    class="etudes__large"
                />
            </template>
            <slot />
            <v-select
                v-if="!filiere.sante && entrees.length > 1"
                v-model="etudes.entree"
                :items="entrees"
                label="Entrée en"
            />
            <v-select
                :model-value="derniere || null"
                :items="annees"
                label="Dernière année débutée"
                @update:model-value="(annee) => (etudes.annee = annee ?? 0)"
            />
            <template v-if="derniere">
                <div class="etudes__large" role="group" aria-label="Années refaites">
                    <p class="mb-1">Années refaites : appuie pour passer à 2, 3 ou 4 fois</p>
                    <v-chip
                        v-for="annee in faites"
                        :key="annee"
                        class="mr-2 mb-2"
                        :class="{ 'est-choisi': fois(annee) > 1 }"
                        :aria-label="`${ordinal(annee)} année, faite ${fois(annee)} fois`"
                        @click="refaire(annee)"
                    >
                        {{ ordinal(annee) }}<template v-if="fois(annee) > 1"> ×{{ fois(annee) }}</template>
                    </v-chip>
                </div>
                <div class="etudes__large" role="group" aria-label="Années sabbatiques et équivalence">
                    <v-select
                        v-if="validees.length > 1"
                        v-model="anneeSuite"
                        :items="choixAnnees(validees)"
                        label="Année sabbatique ou équivalence après la"
                        class="mb-2"
                    />
                    <div class="etudes__suite">
                        <span>Années sabbatiques</span>
                        <NombreInsigne
                            nom="Années sabbatiques"
                            :min="0"
                            :max="SUITE_MAX"
                            :model-value="suivante.sabbatique ?? 0"
                            @update:model-value="(sabbatique) => noter({ sabbatique }, anneeSuite)"
                        />
                    </div>
                    <div class="etudes__suite">
                        <span>Années d'équivalence</span>
                        <NombreInsigne
                            nom="Années d'équivalence"
                            :min="0"
                            :max="SUITE_MAX"
                            :model-value="suivante.equivalences ?? 0"
                            @update:model-value="noterEquivalence"
                        />
                    </div>
                    <v-select
                        v-if="suivante.equivalences"
                        :model-value="niveauAtteint(anneeSuite, suivante)"
                        :items="niveaux"
                        label="Dernière année validée par cette équivalence"
                        class="mt-2"
                        @update:model-value="(niveau) => noter({ niveau }, anneeSuite)"
                    />
                </div>
                <div v-if="etudes.filiere !== 'prepaSante'" class="etudes__large">
                    <p>Diplômes obtenus à la fin de ces années</p>
                    <v-chip-group v-model="etudes.diplomes" multiple filter column aria-label="Diplômes obtenus">
                        <v-chip v-for="annee in validees" :key="annee" :value="annee">
                            {{ ordinal(annee)
                            }}<template v-if="filiere.diplomes[annee]"> : {{ filiere.diplomes[annee] }}</template>
                        </v-chip>
                    </v-chip-group>
                </div>
                <v-checkbox v-if="!enDouble" v-model="etudes.prive" label="Établissement privé" class="etudes__large" />
                <v-expansion-panels class="etudes__large" variant="accordion">
                    <v-expansion-panel title="Alternance, étranger, autres signes">
                        <v-expansion-panel-text>
                            <div class="etudes">
                                <v-select
                                    v-model="anneeSignes"
                                    :items="anneesSignes"
                                    label="Signes de l'année"
                                    class="etudes__large"
                                />
                                <v-checkbox
                                    v-for="{ cle, nom } in SIGNES"
                                    :key="cle"
                                    :model-value="!!signes[cle]"
                                    :label="nom"
                                    @update:model-value="(coche) => noter({ [cle]: !!coche })"
                                />
                                <v-select
                                    :model-value="signes.etranger ?? ''"
                                    :items="pays"
                                    label="Année à l'étranger"
                                    @update:model-value="(etranger) => noter({ etranger })"
                                />
                                <div v-if="!filiere.sante && !enDouble" class="etudes__large">
                                    <p>Concours de santé tenté pendant (LAS)</p>
                                    <v-chip-group
                                        v-model="etudes.las"
                                        multiple
                                        filter
                                        column
                                        aria-label="Années de LAS"
                                    >
                                        <v-chip v-for="annee in faites" :key="annee" :value="annee">{{
                                            ordinal(annee)
                                        }}</v-chip>
                                    </v-chip-group>
                                </div>
                                <v-select
                                    v-model="etudes.fin"
                                    :items="[
                                        { title: 'Rien à signaler', value: '' },
                                        { title: 'Fin de cycle, sans diplôme', value: 'cycle' },
                                        { title: 'Abandon ou échec', value: 'abandon' },
                                    ]"
                                    label="Fin de ces études"
                                    class="etudes__large"
                                />
                                <v-checkbox v-model="etudes.agregation" label="Agrégation" />
                                <v-checkbox v-model="etudes.capes" label="CAPES" />
                            </div>
                        </v-expansion-panel-text>
                    </v-expansion-panel>
                </v-expansion-panels>
            </template>
        </template>
    </div>
</template>

<style scoped>
.etudes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 180px), 1fr));
    gap: 12px;
    align-items: center;
}

.etudes__large {
    grid-column: 1 / -1;
}

.etudes__suite {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
}

.etudes__suite > .nombre {
    margin: 0 0 4px;
}
</style>
